# ColleagueAssistant and ColleagueAssistantWorkflows — Interactive Walkthrough

*An anonymised, interview-friendly walkthrough of the implemented colleague-assistance architecture. Names of the organisation, products, programmes and systems are generic; AWS AgentCore, Amazon Bedrock Agents and Spring Boot are named as technologies.*

---

## How to use this format

- Speak for 60–90 seconds, then pause and invite questions.
- Start with the user journey and architecture map; go deeper only where useful.
- Distinguish what the system does from why the boundaries were chosen.
- Be precise about the roles of the agents, AgentCore, Agent as a Service, and the Spring Boot workflow service.

**Pause prompts**
- “Would you like to focus on the user journey, agent boundaries, workflow execution, or controls?”
- “Is this the right level, or should I walk through an access request end to end?”
- “Which failure mode would be most useful to explore?”

---

## 1) Anchor: the problem and the outcome

ColleagueAssistant gives colleagues a conversational entry point for help across departments and systems. A colleague can ask a question in the web or mobile surface, choose a department such as Technology or HR, and continue in one conversation. Behind that experience, an orchestrator identifies intent and routes the request to the appropriate domain agent. A domain agent can answer directly or delegate a fixed workflow to a specialised agent, including the reasoning agent for colleague-assistance workflows.

For an access request, the workflow can resolve what system the colleague means, identify the appropriate access group from an authoritative source, confirm the proposed action with the colleague, and submit the request through the relevant system. The target architecture described here is achieved and deployed—not a proposal or migration target.

**[PAUSE / SENSE CHECK]**  
“Would it help to start with the request journey, the multi-agent architecture, or the platform and controls?”

---

## 2) High-level architecture map

1. **User surfaces:** Colleagues interact through the ColleagueAssistant web or mobile experience. They select a department (for example, Technology or HR) and ask their question.
2. **Orchestrator agent:** Studies the query using its intent-detection and redirection logic, and routes it to the relevant domain agent.
3. **Domain agents:** Technology, HR, and other domain agents handle their domain’s questions. They can answer directly and can invoke specialised agents or fixed workflows where appropriate.
4. **Reasoning agent on AgentCore:** For supported colleague-assistance workflows, the domain agent can transfer control to the reasoning agent. For an access request, this agent selects and coordinates the appropriate deterministic workflow. It receives the conversation history, user-session details, and correlation/session identifier before execution.
5. **Spring Boot workflow service:** The Spring Boot microservice is the crux of full workflow capability: it implements and coordinates the complex workflow steps and integrations. Amazon Bedrock Agents alone are not sufficient for this workflow complexity. The reasoning agent is deployed on AWS AgentCore; that does not mean AgentCore or a Bedrock Agent replaces the Spring Boot workflow service.
6. **Agent as a Service (AaaS):** The platform service provides the shared security, observability, governance, and related platform controls described in this document.

The reasoning agent can return control to the Technology agent with additional information, a request for confirmation, or a status indicating that the query is resolved. If it cannot resolve the request, it can offer the colleague the choice to connect to a live agent or close the request.

**[PAUSE / SENSE CHECK]**  
“Does the separation between orchestration, domain expertise, and deterministic workflow execution make sense? I can trace a request through those boundaries.”

---

## 3) End-to-end walkthrough: “I need access to system X”

### Normal route

1. **The colleague starts in the web or mobile ColleagueAssistant surface**, chooses a department such as Technology, and describes the need in natural language.
2. **The orchestrator agent interprets the query.** Intent detection and redirection logic determine that this is a Technology access request and route it to the Technology domain agent.
3. **The Technology agent determines the next action.** It may answer a normal technology question itself. For an access request, it delegates to the specialised reasoning agent, which can run the relevant fixed workflow.
4. **The reasoning agent receives context up front:** the conversation so far, user-session details, and the correlation ID or session ID. This allows the workflow to continue with the same interaction and supports traceability across components.
5. **The workflow resolves and validates the request.** For the access-request example, it identifies the intended system, looks up the appropriate access group against an authoritative source, and presents the proposed action for colleague confirmation before submission.
6. **The Spring Boot microservice executes the complex workflow capability**, including the necessary deterministic steps and system integrations. The reasoning agent coordinates the specialised workflow rather than relying on a Bedrock Agent alone to implement the end-to-end complexity.
7. **Control returns appropriately.** The reasoning agent can pass the result or additional information back to the Technology agent, which can continue the conversation; alternatively, the reasoning agent can indicate that the request is resolved. The colleague experiences one continuous assistant interaction.

### If the workflow cannot resolve the request

The reasoning agent does not have to force an automated outcome. It can present options to connect to a live agent or close the request. If the colleague chooses a human, the handoff should preserve the relevant conversation and correlation context so the colleague does not have to start over.

### Controls in the flow

- A colleague confirmation is required before a consequential access request is submitted.
- The orchestrator routes by intent; domain agents own domain-specific handling; the reasoning agent is reserved for supported specialised workflows.
- The workflow uses deterministic steps for actions that need predictable execution and system integration.
- Session and correlation context travel with the delegated work and its result.
- AaaS supplies the shared security, observability, and governance capabilities.
- An unresolved request can be escalated to a live agent or closed rather than silently treated as complete.

**[PAUSE / SENSE CHECK]**  
“Would you like to look at the confirmation boundary, how state moves across agents, or how the workflow behaves when a downstream system fails?”

---

## 4) Deep-dive modules

Use this structure for each topic: **context → how it works → decision/trade-off → failure handling and controls → evidence/metrics**.

### Module A — Problem and data

The architecture addresses a real colleague-support problem rather than adding agents for their own sake. The existing analysis in this walkthrough reports seven months of ColleagueAssistant conversation data (about 53,000 conversations). “Request new access” was about 890 conversations per month, with roughly one in five needing a human. The leading cited cause was difficulty identifying the correct access group; nearly 30% of that demand came from colleagues who knew they needed access but could not name the right group.

Those figures support prioritising a lookup-and-validation workflow: map a colleague’s description to authoritative system and access information, confirm the proposed action, and then execute through a controlled path. They do not, on their own, prove that automation has reduced handoffs; that requires post-launch outcome measurement.

**Evidence to keep current:** data period, definitions of “handoff” and “success,” the denominator used for each rate, and whether the figures are baseline or current production results.

### Module B — Why multiple agents, and what each one owns

The architecture is a routed system, not simply one general-purpose bot:

- **Orchestrator agent:** detects intent and directs a query to the suitable domain agent.
- **Domain agent (for example, Technology or HR):** owns the department’s context and answers or delegates supported work.
- **Reasoning agent:** handles specialised colleague-assistance workflows and coordinates the relevant workflow, with conversation and session context supplied before execution.
- **Spring Boot microservice:** provides the full workflow capability and integrations that require more deterministic control than a Bedrock Agent can provide alone.

This split supports different departmental capabilities and reusable workflows, but it introduces more handoffs and operational boundaries. The interfaces should make ownership explicit: which component is authoritative for intent, workflow state, user confirmation, retries, and final status.

### Module C — AgentCore, Bedrock Agents, Spring Boot, and AaaS

These components have different responsibilities:

- The **reasoning agent is deployed on AWS AgentCore**.
- **Amazon Bedrock Agents alone do not provide the full workflow capability needed here.** The Spring Boot microservice is the crux for implementing and coordinating the more complex, deterministic workflows and integrations.
- **Agent as a Service** supplies shared platform capabilities, including security, observability, and governance, as described in the platform design.

Do not describe the Spring Boot service as merely a legacy handoff implementation or imply that it is being replaced by AgentCore. Likewise, do not imply that AgentCore by itself provides every workflow, business-control, or audit guarantee: those depend on the application design and the actual AaaS/platform implementation.

The key trade-off is not “agent versus no agent.” It is where probabilistic language understanding and routing add value, and where deterministic application code is required for reliable state transitions, validations, and side effects.

### Module D — Achieved architecture and production status

The target state is achieved and deployed. The reasoning agent runs on AgentCore, the Spring Boot microservice provides the workflow capability that supports the complex flows, and AaaS handles the shared platform concerns stated above. This is the implemented architecture—not a proposed design and not a migration from Spring Boot to AgentCore.

Keep implementation claims precise and verifiable. In particular, distinguish:

- deployed agent and service components from features that are merely available in a platform;
- a request being accepted by a service from the downstream action being completed;
- a workflow returning a result from the source system confirming fulfilment;
- platform-level traces from a complete, queryable business audit record.

If a handoff or downstream integration can fail after an upstream component reports success, surface that as an explicit status and reconciliation concern. Do not present an old implementation gap as a current fact unless it has been checked against the deployed system.

### Module E — Context propagation and workflow state

The reasoning agent receives the conversation history, user-session details, and a correlation/session ID beforehand. That is important for continuity, audit, and joining telemetry across the orchestrator, domain agent, reasoning agent, Spring Boot service, and downstream systems.

A robust contract should define the minimum context required, how it is authenticated and protected, which component is authoritative for current workflow state, and how duplicate delivery or retries are handled. Avoid relying on an LLM conversation transcript as the sole durable record of a consequential workflow. Persist explicit workflow state and action outcomes where required, and avoid passing unnecessary sensitive data between agents.

### Module F — Safety, security, observability, and governance

AaaS handles the shared security, observability, and governance aspects described for this platform. The application still needs to enforce workflow-specific controls, such as authorization for the requested system, confirmation before submission, safe handling of sensitive session context, and truthful outcome reporting.

Useful observability should let operators correlate a user request across the agent and service boundaries and answer: what intent was detected, where it was routed, which workflow ran, what action was attempted, whether a human confirmed it, and whether the downstream system completed it. Capture the reason for routing and escalation in structured, access-controlled telemetry where governance requirements permit. Platform traces are useful, but they are not automatically equivalent to a durable business audit trail or proof of downstream fulfilment.

The existing walkthrough describes a need for a governance-grade audit trail, including decision context and long retention. Treat retention duration and required audit fields as requirements to verify with the applicable policy—not as proof that every field is already implemented merely because AaaS provides governance capabilities.

### Module G — Failure handling and human fallback

Failure cases should be explicit at each boundary: intent misclassification, unavailable domain or reasoning agent, Spring Boot timeout, downstream system rejection, duplicate submission, missing/expired session context, and live-agent transfer failure. The user-facing status should distinguish “request received,” “request submitted,” and “access provisioned.” A successful response from an intermediate service must not be mistaken for fulfilment by the downstream system.

When automation cannot safely continue, the reasoning agent can offer a live-agent connection or close the request. Define what “close” means operationally, how unresolved work is recorded, what context accompanies a live handoff, and how the user is told when a handoff cannot be completed.

### Module H — Value and ongoing evaluation

The original analysis reports approximately 180 monthly conversations requiring human help for the access-request journey (based on the stated volume and handoff rate). Treat this as a baseline estimate, not a demonstrated saving. To assess impact, track a clearly defined success rate, human escalation rate and reason, time to resolution, downstream fulfilment/reconciliation, duplicate or failed actions, and colleague satisfaction. Segment by department and workflow so aggregate improvements do not hide regressions.

The earlier walkthrough also identifies “amend or remove access” as a possible next workflow. Reuse should be measured by the amount of shared workflow/platform capability and the quality of outcomes—not assumed from having multiple agents.

**[PAUSE / SENSE CHECK]**  
“Which would you like to explore: workflow failure semantics, end-to-end auditability, or how we would establish that the system improved outcomes?”

---

## 5) Architecture review: what to pressure-test

The architecture is not inherently flawed. The separation between intent routing, departmental expertise, a specialised reasoning agent, deterministic workflow execution, and shared platform controls is a plausible design for complex, consequential workflows. The main risks are around boundaries, state, and guarantees—not simply the number of agents. These questions should be answered before claiming the design is robust:

1. **Why is there a user-selected department and an intent-routing orchestrator?** Is the department selection a hard routing constraint, a hint, or just UI context? What happens when the user selects Technology but asks an HR question, or selects no department?
2. **Who is authoritative for routing?** Can the orchestrator override the selected department? Can a domain agent delegate to another domain agent, and how are loops, repeated delegation, and maximum hop counts prevented?
3. **What does “deterministic workflow” mean in practice?** Are workflow steps and transitions explicitly modelled in Spring Boot, or can an agent choose arbitrary tools/actions? Which actions are allowlisted and enforced server-side?
4. **Where does durable workflow state live?** Is it in the Spring Boot service, another store, or agent/session memory? How is state recovered after timeout, process restart, or a user returning later?
5. **How is the user authorized?** Is identity propagated and independently checked against the requested system and access group at execution time, rather than trusting the conversational context or the agent’s interpretation?
6. **What exactly does colleague confirmation authorize?** Does the confirmation bind to a specific system, access group, user, and request payload? What happens if those details change between confirmation and submission?
7. **How are retries and duplicate actions made safe?** Are requests idempotent, and is there a durable record of the downstream request ID and final fulfilment status?
8. **What is the end-to-end success contract?** Can the assistant distinguish accepted, submitted, approved, and provisioned? How are downstream failures reconciled and communicated?
9. **How much context is shared across agents?** Are conversation history and session details minimized, protected, and filtered by role? Is the correlation/session ID safe to use as a lookup key without becoming an authorization mechanism?
10. **What does AaaS guarantee versus what does each application own?** Which controls are enforced centrally, and who owns workflow-specific authorization, retention, data minimization, audit completeness, and incident response?
11. **Can an operator reconstruct a decision?** Are routing reasons, workflow versions, tool/API calls, confirmations, errors, and final outcomes joined in structured telemetry with appropriate access controls and retention?
12. **How does human fallback behave under failure?** Is the conversation and workflow context transferred securely? What happens if the live-agent platform or its routing service is unavailable, or the user declines escalation?
13. **How are agent and workflow changes evaluated?** Are there regression tests and representative evaluations for intent routing, wrong-department inputs, ambiguous access names, prompt injection, authorization boundaries, and downstream failure scenarios?
14. **What are the latency and availability budgets across the chain?** Which component owns retries, timeouts, circuit breaking, and graceful degradation? Is a multi-agent path still acceptable for straightforward questions?
15. **What evidence supports the claim that the achieved system is working?** Are handoff, completion, time-to-resolution, error, and user-experience metrics measured against a defined baseline and segmented by workflow?

A particularly important design principle is that the LLM may interpret and route, but authorization, confirmation binding, workflow transitions, idempotency, and final action status should be enforced by trusted application services. The architecture becomes risky if an agent’s natural-language conclusion is treated as proof that an access change was authorized or completed.

---

## 6) Wrap-up

**One-sentence summary:** ColleagueAssistant routes a colleague’s request from a web or mobile surface through an intent-aware orchestrator and the relevant domain agent; for supported workflows, a reasoning agent deployed on AgentCore coordinates with a Spring Boot service that supplies the complex deterministic workflow capability, while Agent as a Service provides shared security, observability, and governance.

**What is achieved:** The target architecture is deployed, not merely proposed. The reasoning agent is on AgentCore; Spring Boot remains central to full workflow execution; AaaS handles the shared platform concerns described here.

**The central trade-off:** A seamless conversational experience and reusable domain/workflow capabilities require additional agent and service boundaries. The system is sound only if routing, state, authorization, confirmation, failure semantics, and end-to-end outcome reporting are explicit and tested.

**[PAUSE / SENSE CHECK]**  
“Which risk would you challenge first: routing correctness, workflow execution and retries, authorization and confirmation, or proving end-to-end fulfilment?”
