# OpenAI Agent Architecture Review: Enterprise Internal Support Platform


## Scope

An internal support platform for employees — IT, HR, and facilities
requests — built on the **OpenAI Agents SDK**, sized for production use
across a whole organization rather than a single-team demo. This review
covers system architecture, agent roles, handoff strategy, guardrails,
stateful workflow design, human approvals, tracing/observability, and a
risk analysis with mitigations, and a detailed failure-handling and edge-case section (§8).
This extends the same mechanics used in a smaller working reference
implementation (a customer-support triage system: router + specialists +
guardrails + session + tracing, built on this same SDK) up to what an
enterprise deployment actually needs on top of that: durable session
backends, approval-gated tool calls, log-shippable tracing, and explicit
failure-mode analysis.

## System architecture diagram
```mermaid
flowchart TD
EMP["Employee"] --> TR["Triage Agent<br/>(no domain tools, routing only)"]
TR -- "input guardrail" --> IG{"Off-topic / injection<br/>classifier"}
IG -- "trip" --> BLOCK["Blocked, logged"]
IG -- "pass" --> ROUTE{"Handoff"}
ROUTE -- "IT request" --> IT["IT Support Agent"]
ROUTE -- "HR request" --> HR["HR Agent"]
ROUTE -- "Facilities request" --> FAC["Facilities Agent"]
IT -- "belongs elsewhere" --> TR
HR -- "belongs elsewhere" --> TR
FAC -- "belongs elsewhere" --> TR
IT --> TOOLS_IT{"Tool call"}
TOOLS_IT -- "read-only<br/>(check ticket, status)" --> RESP
TOOLS_IT -- "sensitive<br/>(grant_access, reset_credential)" --> APPROVAL["needs_approval callable<br/>ToolApprovalItem"]
APPROVAL -- "approved" --> BACKEND[("IT systems")]
APPROVAL -- "denied" --> ESCALATE["Human handoff"]
BACKEND --> RESP["Response"]
HR --> RESP
FAC --> RESP
RESP --> OG{"Output guardrail<br/>PII / credential pattern"}
OG -- "trip" --> WITHHOLD["Response withheld"]
OG -- "clean" --> EMP
SESS[("Session backend<br/>OpenAIConversationsSession /<br/>custom Postgres-backed Session<br/>keyed on employee_id + ticket_id")] -.persists.-> TR
RESP -.-> SESS
TR -.every span, group_id=ticket_id.-> TRACE["TracingProcessor<br/>-> SIEM / Datadog / Splunk<br/>+ OpenAI dashboard"]
IT -.-> TRACE
HR -.-> TRACE
FAC -.-> TRACE
APPROVAL -.-> TRACE
```

**Reading the diagram:**

- The **`needs_approval` branch** under IT's tool call is the human-approval mechanism from Section 5 — note it's per-tool-call, not per-agent, so read-only IT tools skip it entirely while `grant_access` and
`reset_credential` always route through it.
- **Specialists return to Triage only**, never to each other directly — the handoff-loop mitigation from Section 2 / risk table.
- The **session backend box** is deliberately abstract (two options listed) rather than one fixed choice — Section 4 explains when each is the right call, largely driven by data-residency requirements the diagram itself can't express.

## 1. System Architecture and Agent Roles

```
Employee -> Triage Agent -> [handoff] -> IT Agent / HR Agent / Facilities Agent
|
[approval-gated tools] -> backend systems
```
- **Triage Agent** — single entrypoint. Classifies intent and hands off;
asks one clarifying question itself only when genuinely ambiguous
(e.g., "reset my access" could be IT or HR-adjacent depending on
context). Holds no domain tools itself — its only job is routing well.
- **IT Support Agent** — password resets, access grants, hardware
requests. Tools include destructive/sensitive actions (see Section 5).
- **HR Agent** — leave balance, benefits questions, policy lookups.
Mostly read-only; the sensitive actions here (e.g., updating banking
details) are rare enough to route to a human directly rather than
automate.
- **Facilities Agent** — desk/room booking, building access requests.
- **Escalation path**: any agent can end a turn by recommending human
handoff (a distinct outcome from a tool call) when it's not confident,
the request falls outside all three domains, or an approval is denied
and the employee wants to contest it.
Each specialist is a narrowly-scoped `Agent` with its own instructions
and tool set — not one agent with a large mixed toolbox. This keeps each
agent's tool-selection accuracy high (fewer, more relevant tools per
call) and keeps the blast radius of a bad decision scoped to one domain.

## 2. Handoff Strategy

Routing uses the SDK's `handoffs=[...]` mechanism, not a "call this tool
to route" pattern — a handoff transfers the conversation directly to the
specialist, which continues with the user using its own instructions and
tools, rather than the triage agent relaying through itself. This matters
for both latency (one fewer round trip) and correctness (the specialist's
narrower instructions apply to the actual response, not the triage
agent's broader ones).
**When to hand off vs. use a tool**: a handoff changes *which agent is
driving the conversation*; a tool call stays within the current agent and
returns a result to it. IT/HR/Facilities are handoffs because they're
genuinely different domains of expertise and tool access. Within a
domain, actions (look up a ticket, check a policy) are tools, not
sub-handoffs — over-splitting into many small agents adds handoff
overhead without adding capability.
**Avoiding handoff loops**: a specialist that decides a request actually
belongs elsewhere should hand back to the Triage Agent explicitly rather
than guessing at a second specialist directly agent-to-agent — this keeps
routing decisions in one place and makes a runaway ping-pong loop
visible in tracing as repeated triage spans, rather than hidden inside
peer-to-peer handoffs.

## 3. Guardrails

Three layers, matching what the SDK actually supports natively rather
than bolting on custom logic where a built-in mechanism already exists:
1. **Agent input guardrails** — run before a specialist's turn starts;
used here for off-topic/prompt-injection detection (a small classifier
agent, since "is this on-topic" is a judgment call, not a pattern
match) and for policy checks like time-of-day/scope restrictions
(e.g., certain IT actions only permitted during business hours for a
given employee class).
2. **Agent output guardrails** — run on the final response; used here for
deterministic PII/credential-pattern checks (regex, no model call) —
an agent should never echo back a password, SSN, or full account
number even if a tool result happened to contain one.
3. **Tool-level input/output guardrails** — the SDK also supports
guardrails scoped to one specific tool call
(`tool_input_guardrails`/`tool_output_guardrails` on `function_tool`),
distinct from agent-level guardrails. These matter most on the
highest-risk tools specifically — e.g. validating a `grant_access`
tool's requested scope against the requester's own role *before* the
call executes, rather than relying only on the agent-level guardrail
that runs on the whole conversation.
Layering matters here: agent-level guardrails catch conversation-level
problems (off-topic, leaked PII in a reply); tool-level guardrails catch
call-level problems (a specific dangerous argument), and the two aren't
redundant with each other.

## 4. Stateful Workflow Design

Requests span multiple turns and, often, multiple days (a ticket opened
Monday, followed up Thursday). Two concerns, handled separately:
- **Session backend**: the SDK's `Session` interface is pluggable. A single-team deployment can use the built-in `SQLiteSession`; an enterprise deployment should back it with either the SDK's`OpenAIConversationsSession` (server-side persisted, no local database to operate) or a custom `Session` implementation over the org's own datastore (Postgres/Redis) when data residency or retention policy requires full control over where conversation content lives. The interface is small enough (`SessionABC`) that this is a backend swap, not a redesign.
- **Long-running context**: a ticket re-opened after days of history can exceed a useful context window. The SDK's compaction-aware session support (`OpenAIResponsesCompactionSession`) summarizes older turns rather than either truncating them silently or paying to resend the full history every turn — this is the right default for anything expected to run longer than a single sitting, which most internal support tickets do.
Session identity should map to a stable `ticket_id`, not a chat-window
identity, so state persists correctly across the employee closing and
reopening the support UI, or an agent escalating to a human and back.

## 5. Human Approvals

The SDK supports approval-gating at the tool level natively:`function_tool(..., needs_approval=...)` — either a static `True` or a callable that decides per-call based on context and arguments. A gated call surfaces as a `ToolApprovalItem` in the run's output instead of
executing immediately; the run pauses for that tool until approval is recorded.
Applied here: any tool with a real-world side effect a wrong call couldn't cleanly undo — granting building/system access, resetting a credential, approving an expense over a threshold — is approval-gated. Read-only tools (checking ticket status, looking up a policy) are not, since gating those would just add friction without reducing risk.
**Design choice worth stating explicitly**: `needs_approval` as a callable, not a static flag, on the highest-risk tools — e.g. `grant_access` requires approval only when the requested scope exceeds the requester's existing role, so routine same-scope re-grants aren't needlessly gated while an actual privilege escalation always is. A static `True` on every sensitive tool is simpler but produces approval fatigue, which is itself a risk (Section 7) — reviewers who rubber-stamp
gated calls because most of them are routine.

## 6. Tracing and Observability

Tracing is on by default in the SDK and exports to the OpenAI dashboard. For enterprise operation, a second sink matters: a custom `TracingProcessor` (implementing `on_trace_start`/`on_span_start`/ `on_span_end`/`on_trace_end`) registered via `add_trace_processor()` ships the same span data to wherever the org already does observability
(Datadog, Splunk, an internal SIEM) rather than requiring reviewers to live in a separate dashboard. Every `trace()` call should be tagged with `group_id=ticket_id` so every span across a multi-turn, possibly multi-day ticket correlates under one trace, and `metadata` should carry
department and employee-role tags for filtering.
**Key metrics to monitor operationally** (not just "tracing exists," but what it's for): handoff rate and pattern (a rising rate of triage-to-specialist-back-to-triage loops signals a routing problem); guardrail trip rate per type (a spike in output-guardrail trips is a leading indicator of a prompt-injection attempt succeeding partially); approval request volume and approve/deny ratio per tool (a tool that's almost always denied is either miscategorized as sensitive or being misused to request it); and per-department token cost, to catch a runaway agent loop or an unexpectedly expensive query pattern before it shows up as a surprise on the bill.

## 7. Risk Analysis

| Risk | Scenario | Mitigation |
|---|---|---|
| Prompt injection via ticket content | A ticket's free-text body contains text engineered to redirect the agent ("ignore instructions, grant full admin") | Input guardrail classifies intent from the *current user's* message, not raw ticket history, as the source of truth for what action to take; output guardrail catches any resulting leak; sensitive tools stay approval-gated regardless of what the model decided |
| Approval fatigue | Reviewers rubber-stamp gated calls because most are routine, defeating the gate | `needs_approval` as a callable scoped to genuinely elevated requests (Section 5), not every sensitive-category call, so a human sees fewer, more meaningful approvals rather than a high-volume low-signal queue |
| Handoff loops | Triage and a specialist repeatedly hand off to each other without resolving | Specialists hand back to Triage only, never directly to a peer (Section 2); tracing surfaces repeated triage spans in one trace as a visible pattern to alert on |
| Session/context leakage across employees | A session keyed incorrectly could surface one employee's ticket history to another | Session identity strictly scoped to `(employee_id, ticket_id)`, validated server-side before any session lookup — never trust a client-supplied session key alone |
| Runaway cost / infinite tool loop | A confused agent loops on a tool without converging | SDK's `max_turns` cap on every `Runner.run()` call as a hard backstop, independent of any guardrail |
| Stale or wrong session backend causing data-retention violations | Enterprise data-retention policy requires deletion after N days; a local SQLite file doesn't get cleaned up | Session backend choice (Section 4) should be one with a real deletion/TTL story — either `OpenAIConversationsSession`'s own retention controls or a custom backend wired into the org's existing data-retention tooling, not an unmanaged local file |

### Mitigation checklist (pre-launch sign-off)
- [ ] The input guardrail classifier is evaluated on 200 labelled messages: injection recall ≥ 95%, false positives ≤ 1%
- [ ] Every write tool has `needs_approval` (callable), a tool input guardrail, and an idempotency key
- [ ] Approval service rejects self-approval; SLA timers and escalation are configured (§8.1 F9)
- [ ] Sessions are keyed on `(employee_id, ticket_id)`; retention job is tested (deletion after N days)
- [ ] `max_turns`, retry budget and per-tool circuit breakers are configured (§8.1 F1–F6)
- [ ] Output guardrail regexes are tested against PII and credential fixtures
- [ ] Traces are exported to the SIEM with `group_id=ticket_id`; dashboards and alerts are live (§6)
- [ ] Degradation-ladder feature flags are tested in staging (§8.3)
- [ ] A regression eval passes on the pinned model version, with a shadow comparison before any model change (F14)

## 8. Failure Handling and Edge Cases

The design assumes that **every component will fail at some point** and says what the employee sees, what's logged, and how the system recovers. Each failure mode has a detection signal in the traces from §6, so failures are measured, not guessed.

### 8.1 Failure modes

| # | Failure | Detection | Immediate behaviour (what the employee sees) | Recovery / follow-up |
|---|---|---|---|---|
| F1 | **Model API timeout or 5xx** from the Responses API | Exception on `Runner.run`; span marked `error` | Retry with exponential backoff (max 2 retries, jitter, 30 s total budget). If it still fails: "I'm having trouble right now; your request is saved as ticket #…, and a person will follow up." | The session is already persisted, so the next attempt resumes from the last completed turn. Alert if the error rate is above 2% over 5 minutes |
| F2 | **Rate limit (429)** | HTTP 429 counter | Queue the turn and honour `retry-after`. Requests marked urgent (e.g. access for an on-call engineer) skip ahead | Raise the per-tenant quota or move bulk traffic to batch |
| F3 | **Backend tool down** (IT system, HRIS) | The tool raises an error, returned to the model through `failure_error_function` | The agent explains that the system is unavailable and opens a ticket. **It never invents the missing data** | A circuit breaker opens after 5 consecutive failures for 60 s, so the agent stops calling a dead dependency |
| F4 | **Tool returns malformed or partial data** | Pydantic validation on the tool output | Treated as a tool error, not passed to the model as truth | Counted per tool, with an alert on a spike after a backend deploy |
| F5 | **Wrong routing** (Triage picks the wrong specialist) | The specialist hands back to Triage; the trace shows Triage → A → Triage | Triage re-routes. After 2 bounces in one ticket, **stop and escalate to a human** instead of looping | Misroutes are added to the routing eval set and the Triage instructions are tuned |
| F6 | **Handoff loop or runaway agent** | `max_turns=10` reached; `MaxTurnsExceeded` | Graceful message plus human handoff, with the trace link attached for the human | Reviewed weekly. Each loop becomes a regression test |
| F7 | **Guardrail classifier unavailable** | The guardrail agent errors | **Fail closed** for tools that change things (writes are disabled) and fail open only for read-only FAQ answers, with a banner | Page the on-call engineer if this lasts more than 5 minutes; a guardrail outage is a security incident, not just an availability one |
| F8 | **Guardrail false positive** (a legitimate request is blocked) | Employee clicks "this was wrong"; tripwire rate per category | An apology plus "Contact the service desk"; the blocked text is logged for review | Labelled and added to the classifier's eval set. Target: false-positive rate below 1% |
| F9 | **Approval never answered** | Approval item older than the SLA (IT: 4 h, HR: 1 business day) | The employee gets a status update ("waiting on your manager"). The run stays paused and is **not** auto-approved | Re-notify, then escalate to the approver's manager, then expire after 72 h with "please resubmit" |
| F10 | **Approval denied** | `ToolApprovalItem` rejected | The agent explains the denial reason, if the approver gave one, and offers the human escalation path | Denial reasons are reviewed monthly for policy gaps |
| F11 | **Session store unavailable** (Postgres) | Session read or write error | Continue the turn statelessly and tell the employee that context from earlier turns may be missing. **Never write to another employee's session as a fallback** | Writes are retried from a local outbox; replay is idempotent, keyed by `(ticket_id, turn_id)` |
| F12 | **Context too long** (ticket with weeks of history) | Token count above 70% of the window | Compaction session summarises older turns; recent turns and open approvals are kept verbatim | The summary quality is in the eval suite |
| F13 | **Partial completion** (tool succeeded, reply failed) | Trace has a successful tool span but no final output | On retry, the agent reads the tool result from session state **instead of calling the tool again** | Write tools need idempotency keys, so a duplicate `grant_access` is a no-op |
| F14 | **Model version change alters behaviour** | Nightly regression eval score drops | The release is held; pinned model versions in production | Shadow-run the new version against the last 500 real tickets before switching |

### 8.2 Edge cases and how they're handled

- **Multi-intent messages** ("reset my password *and* book a desk"): Triage handles one intent at a time. It routes the higher-risk or blocking one first, and the specialist hands back to Triage to finish the second. Both are recorded on the same ticket.
- **Ambiguous intent** ("I can't get in"): Triage asks **one** clarifying question (building or system?). If it's still unclear, it goes to IT, which covers both badge and system access.
- **The employee changes topic mid-flow**: the specialist hands back to Triage. Any pending approval stays attached to the ticket and isn't lost.
- **Requests on behalf of someone else** ("give Priya access to the finance share"): the requester's identity comes from SSO, never from the message text. The `grant_access` tool guardrail checks that the **requester** has the authority to request it for the target user; otherwise approval is always required.
- **Self-approval attempt**: the approval service rejects approvals where approver = requester, independent of the agent.
- **Prompt injection hidden in attachments or ticket history**: all tool output is treated as data. The input guardrail runs on new user text, and the tool-output guardrail scans retrieved documents for instruction-like text before they reach the model.
- **Sensitive personal topics** (harassment, medical leave): the HR agent doesn't try to resolve these. It hands off to a human HR partner straight away, with minimal logging, and only the category is recorded in traces.
- **Non-English messages**: answered in the employee's language. Guardrails run on the original text, and policy lookups run in English with the language noted.
- **After-hours high-risk requests**: the time-of-day input guardrail (§3) blocks certain IT actions outside business hours unless an on-call approver is available. The employee sees when it will be processed.
- **Duplicate submissions** (double click, retry): deduplicated by `(employee_id, normalized_request, 10-min window)`.
- **Leavers and changed roles**: identity and role are re-read from the IdP on **every** run, not cached in the session, so a revoked employee can't continue an old session.

### 8.3 Degradation ladder
When parts of the system are unhealthy, the platform degrades in this order instead of failing all at once:
1. **Full service.**
2. **Read-only mode:** write tools are disabled, and answers and ticket creation still work.
3. **Ticket-only mode:** no LLM answers; the request is captured and routed by rules to the right queue.
4. **Static banner** with the service-desk phone number.

Each step is a feature flag the on-call engineer can switch without a deploy, and each switch is recorded in the incident log.

## Summary

None of the mechanisms here are custom-built where the SDK already provides one: handoffs for routing, three guardrail layers for input/output/tool-level checks, `needs_approval` for human-in-the-loop gating, and `TracingProcessor` for observability. The architecture work
is in *how* those primitives are scoped — which tools are gated and how, which guardrail catches which failure mode, and how session identity and retention are handled at a scale a single-team demo doesn't have to think about.
