# ColleagueAssistant and ColleagueAssistantWorkflows — Interactive Walkthrough

*An anonymised, interview-friendly walkthrough of the implemented colleague-assistance architecture. Names of the organisation, products, programmes and systems are generic; AWS AgentCore, Amazon Bedrock Agents, and Spring Boot are named as technologies.*

---

## How to use this format

- Speak for 60–90 seconds, then pause and invite questions.
- Start with the user journey and architecture map; go deeper only where useful.
- Distinguish the role of the orchestrator from the domain agent’s contextual assessment.
- Be precise about the roles of AgentCore, the reasoning agent, the Spring Boot workflow service, and Agent as a Service.

**Pause prompts**
- “Would you like to focus on the user journey, routing responsibilities, workflow execution, or controls?”
- “Is this the right level, or should I walk through an access request end to end?”
- “Which failure mode would be most useful to explore?”

---

## 1) Anchor: the problem and the outcome

ColleagueAssistant gives colleagues a conversational entry point for help across departments and systems. In the web or mobile surface, the colleague must select a department—such as Technology or HR—before asking a question. The orchestrator then routes the request to that department’s domain agent. The domain agent handles the department’s context and can recommend that a specialised workflow is needed. The orchestrator remains the authority that decides whether to route the request to the reasoning agent.

For an access request, the reasoning agent coordinates a workflow that can resolve what system the colleague means, identify the appropriate access group from an authoritative source, confirm the proposed action with the colleague, and submit the request through the relevant system. The reasoning agent is deployed on AgentCore and is a Spring Boot microservice wrapped as an AgentCore agent; Spring Boot supplies the full workflow capability. The target architecture described here is achieved and deployed—not merely proposed.

**[PAUSE / SENSE CHECK]**  
“Would it help to start with the request journey, the routing contract, or the platform and controls?”

---

## 2) High-level architecture map

1. **User surfaces:** Colleagues use the ColleagueAssistant web or mobile experience. They select a department and ask their question. Department selection is required to begin the flow.
2. **Orchestrator agent:** Receives the selected department and query, routes the initial request to that department’s domain agent, and owns all agent-to-agent routing decisions. It also applies the intent-detection and routing policy when deciding whether to invoke a workflow.
3. **Domain agents:** Technology, HR, and other domain agents handle their department’s context. A domain agent can answer directly or return a structured recommendation to the orchestrator that a particular workflow is required. Domain agents do not delegate directly to each other or invoke the reasoning agent themselves.
4. **Reasoning agent on AgentCore:** For an eligible workflow, the orchestrator invokes the reasoning agent. It receives the conversation, user-session details, and correlation/session identifier, and owns the workflow state and workflow logic.
5. **Spring Boot workflow capability:** The reasoning agent is a Spring Boot microservice wrapped as an AgentCore agent. Spring Boot is the crux of the full workflow capability, implementing and coordinating complex, deterministic steps and integrations. Amazon Bedrock Agents alone cannot handle this workflow complexity.
6. **Agent as a Service (AaaS):** The platform service provides shared security, observability, governance, and related platform controls as described in this document.

**Routing ownership is deliberately split between assessment and decision:** the domain agent uses its subject-matter context to assess whether a workflow is needed and returns a recommendation; the orchestrator owns the actual routing decision and control transfer. After the reasoning agent returns a structured outcome to the orchestrator, the orchestrator sends control back to the originating domain agent when it should continue the colleague conversation. The reasoning agent does not call domain agents directly.

```mermaid
sequenceDiagram
    actor User as Colleague (web/mobile)
    participant UI as ColleagueAssistant UI
    participant O as Orchestrator agent
    participant D as Selected domain agent
    participant R as Reasoning agent (Spring Boot on AgentCore)
    participant A as AaaS / shared platform controls
    participant S as Downstream systems

    User->>UI: Select department + submit query
    UI->>O: Department, query, session/user context
    O->>D: Route to selected department agent
    D-->>O: Answer, or workflow recommendation + gathered context
    Note over O,D: Domain agent assesses workflow need; orchestrator owns routing
    alt No workflow needed
        O->>D: Continue/compose domain response as needed
        D-->>O: Domain answer
        O-->>UI: Response
    else Workflow required and allowed by routing policy
        O->>R: Invoke workflow with conversation, session, correlation ID, context
        R->>A: Use shared security, observability, governance controls
        R->>S: Execute deterministic workflow steps/integrations
        S-->>R: Action result/status
        R-->>O: Structured outcome + workflow state/status
        O->>D: Resume originating domain agent with outcome
        D-->>O: Colleague-facing explanation or next question
        O-->>UI: Response in same interaction
    end
```

If the reasoning agent cannot resolve the request, its outcome can ask the orchestrator to return control to the domain agent to offer the colleague a live-agent connection or close the request. An unresolved workflow must not be presented as complete.

**[PAUSE / SENSE CHECK]**  
“Does the distinction between the domain agent’s recommendation and the orchestrator’s routing decision make sense? I can trace an access request through the sequence.”

---

## 3) End-to-end walkthrough: “I need access to system X”

### Normal route

1. **The colleague starts in the web or mobile ColleagueAssistant surface**, selects Technology, and describes the need in natural language.
2. **The orchestrator sends the request to the selected Technology domain agent.** The department selection determines which domain agent is initially engaged; the orchestrator is still the component that performs the routing.
3. **The Technology agent assesses the request in its domain context.** It may answer a normal technology question itself. If it determines an access workflow is needed, it returns a structured recommendation to the orchestrator, including the workflow type and relevant gathered context. This is an assessment, not a control transfer.
4. **The orchestrator decides whether to invoke the reasoning agent.** It applies its intent-detection/routing logic and policy to the domain agent’s recommendation. If the workflow is not appropriate or the signal is ambiguous, it can keep the interaction with the domain agent rather than invoke the workflow.
5. **The orchestrator invokes the reasoning agent on AgentCore** with the conversation, user-session details, correlation/session identifier, and the domain context needed for execution. The reasoning agent is the Spring Boot microservice wrapped as an AgentCore agent and owns workflow state.
6. **The reasoning agent runs the workflow.** For an access request, it identifies the intended system, looks up the appropriate access group against an authoritative source, and presents the proposed action for colleague confirmation before submission. Spring Boot provides the deterministic workflow steps and integrations; a Bedrock Agent alone does not provide this full capability.
7. **The reasoning agent returns a structured outcome to the orchestrator.** For example: resolved, needs colleague input, unable to resolve, failed, or live-agent option required. It reports the actual workflow/action status, not merely a generic success.
8. **The orchestrator resumes the originating domain agent** with that outcome and the relevant workflow context. The domain agent can explain the result, ask a follow-up question, or offer the next step. The orchestrator returns the response through the same colleague interaction.

### Workflow not needed or uncertain

If the domain agent can answer without a workflow, it returns an answer for the orchestrator to deliver. If the workflow recommendation is missing, ambiguous, or not allowed by routing policy, the orchestrator does not blindly invoke the reasoning agent; it can keep the request with the domain agent for clarification or a normal answer.

### If the reasoning agent cannot resolve the request

The reasoning agent returns an unresolved/fallback outcome to the orchestrator. The orchestrator resumes the originating domain agent, which can offer the colleague options to connect to a live agent or close the request. If the colleague chooses a human, the handoff should preserve relevant conversation and correlation context. The reasoning agent does not directly route to the domain agent or live-agent service.

### Controls in the flow

- Department is selected before the query is routed to a domain agent.
- The domain agent assesses workflow need; the orchestrator owns all routing and control transfers.
- Domain agents do not delegate to each other. The reasoning agent does not call the domain agent directly.
- A colleague confirmation is required before a consequential access request is submitted.
- The reasoning agent owns workflow state; session and correlation context accompany delegated work and its result.
- Spring Boot implements the full deterministic workflow capability and integrations.
- AaaS supplies shared security, observability, and governance capabilities.
- An unresolved workflow can return to the domain agent for live-agent or close options instead of being silently treated as complete.

**[PAUSE / SENSE CHECK]**  
“Would you like to look at the workflow recommendation contract, the return path, or how the workflow behaves when a downstream system fails?”

---

## 4) Deep-dive modules

Use this structure for each topic: **context → how it works → decision/trade-off → failure handling and controls → evidence/metrics**.

### Module A — Problem and data

The architecture addresses a real colleague-support problem rather than adding agents for their own sake. The existing analysis in this walkthrough reports seven months of ColleagueAssistant conversation data (about 53,000 conversations). “Request new access” was about 890 conversations per month, with roughly one in five needing a human. The leading cited cause was difficulty identifying the correct access group; nearly 30% of that demand came from colleagues who knew they needed access but could not name the right group.

Those figures support prioritising a lookup-and-validation workflow: map a colleague’s description to authoritative system and access information, confirm the proposed action, and execute through a controlled path. They do not, on their own, prove that automation has reduced handoffs; that requires post-launch outcome measurement.

**Evidence to keep current:** data period, definitions of “handoff” and “success,” the denominator used for each rate, and whether the figures are baseline or current production results.

### Module B — Agent responsibilities and routing contract

The architecture is a routed system with one control authority:

- **Orchestrator agent:** receives the required department selection and query, routes initially to that department’s domain agent, evaluates workflow recommendations against its intent/routing logic, and performs every agent-to-agent control transfer.
- **Domain agent (for example, Technology or HR):** owns department context, answers domain questions, and assesses whether a specialised workflow is needed. It returns a structured recommendation to the orchestrator; it does not route to another agent.
- **Reasoning agent:** is invoked by the orchestrator for an eligible workflow, owns workflow state, and returns a structured result to the orchestrator.
- **Spring Boot microservice:** is the implementation wrapped as the reasoning agent and provides the full workflow capability and integrations that require deterministic control.

This split avoids two competing routing authorities. The domain agent contributes context-sensitive classification; the orchestrator makes the actual route decision. Define the recommendation/result schemas, allowed workflow types, uncertainty behavior, and maximum routing/return transitions so that a recommendation cannot become an unbounded delegation loop.

### Module C — AgentCore, Bedrock Agents, Spring Boot, and AaaS

These components have different responsibilities:

- The **reasoning agent is deployed on AWS AgentCore**.
- The reasoning agent is **a Spring Boot microservice wrapped as an AgentCore agent**. Spring Boot is the crux of full workflow capability, including the complex deterministic steps and integrations.
- **Amazon Bedrock Agents alone do not provide the full workflow capability needed here.**
- **Agent as a Service** supplies shared platform capabilities, including security, observability, and governance, as described in the platform design.

Do not describe the Spring Boot service as merely a legacy handoff implementation or imply it is being replaced by AgentCore. AgentCore hosts the reasoning agent; it does not replace the Spring Boot workflow implementation. Likewise, do not imply that platform controls eliminate the need for application-level authorization, confirmation, state, and truthful outcome reporting.

The key trade-off is where language understanding and context-sensitive classification add value, and where deterministic application code is required for reliable workflow state transitions and side effects.

### Module D — Achieved architecture and production status

The target state is achieved and deployed. The orchestrator routes first to the selected department agent; that agent can recommend a workflow; the orchestrator makes the routing decision to invoke the reasoning agent; and the reasoning agent returns its outcome through the orchestrator to the originating domain agent when conversation should continue. The reasoning agent runs on AgentCore as a Spring Boot microservice, and AaaS handles the shared platform concerns stated above.

Keep implementation claims precise and verifiable. Distinguish:

- deployed agent and service components from features merely available in a platform;
- a workflow recommendation from an orchestrator routing decision;
- a request being accepted by a service from a downstream action being completed;
- a workflow returning a result from the source system confirming fulfilment;
- platform-level traces from a complete, queryable business audit record.

### Module E — Context propagation and workflow state

The reasoning agent receives the conversation, user-session details, and correlation/session ID beforehand. The user identity and conversation context are bound to one session. The reasoning agent owns workflow state. This supports continuity and correlation across the orchestrator, domain agent, reasoning agent, Spring Boot workflow, and downstream systems.

A robust interface should still define what context is passed, how each component verifies the session/user binding, how stale or expired sessions are handled, and how the workflow recovers after timeout, retry, or service restart. A correlation/session ID supports continuity and tracing; it should not be treated as an authorization credential by itself. Avoid passing more sensitive conversation content than the workflow needs.

### Module F — Safety, security, observability, and governance

AaaS handles the shared security, observability, and governance aspects described for this platform. The application still needs workflow-specific controls, such as authorization for the requested system, confirmation before submission, safe handling of session context, and truthful outcome reporting.

Useful observability should correlate the user request across the orchestrator, domain recommendation, reasoning workflow, Spring Boot transitions, and downstream systems. Operators should be able to answer: what department was selected, what intent was identified, what recommendation was made, why the orchestrator routed (or did not route) to reasoning, which workflow ran, what action was attempted, whether the colleague confirmed, and whether the downstream system completed it. Platform traces are valuable, but are not automatically equivalent to a durable business audit trail or proof of downstream fulfilment.

The existing walkthrough describes a need for a governance-grade audit trail, including decision context and long retention. Treat retention duration and required audit fields as requirements to verify with applicable policy—not as proof that every field is already implemented merely because AaaS provides governance capabilities.

### Module G — Failure handling and human fallback

Failure cases should be explicit at each boundary: incorrect department selection, intent misclassification, missing or ambiguous domain recommendation, unavailable agent, Spring Boot timeout, downstream system rejection, duplicate submission, missing/expired session context, and live-agent transfer failure. Define which component owns timeouts and retries, how workflow state is resumed, and how the colleague sees pending versus completed status.

The reasoning agent returns unresolved/fallback status to the orchestrator; the orchestrator resumes the originating domain agent; the domain agent offers a live-agent connection or close option. This keeps routing centralized. Define how unresolved work is recorded and what the colleague is told if a live-agent transfer cannot be completed.

### Module H — Value and ongoing evaluation

The original analysis reports approximately 180 monthly conversations requiring human help for the access-request journey (based on the stated volume and handoff rate). Treat this as a baseline estimate, not a demonstrated saving. To assess impact, track a clearly defined success rate, human escalation rate and reason, time to resolution, downstream fulfilment/reconciliation, duplicate or failed actions, and colleague satisfaction. Segment by department and workflow so aggregate improvements do not hide regressions.

The earlier walkthrough also identifies “amend or remove access” as a possible next workflow. Reuse should be measured by the amount of shared workflow/platform capability and the quality of outcomes—not assumed from having multiple agents.

**[PAUSE / SENSE CHECK]**  
“Which would you like to explore: workflow failure semantics, end-to-end auditability, or how we would establish that the system improved outcomes?”

---

## 5) Architecture review: what to pressure-test

The architecture is not inherently flawed. Centralized routing, domain-specific assessment, and a specialized deterministic workflow can be a reasonable design. The critical interface is the handoff contract: the domain agent recommends; the orchestrator decides; the reasoning agent executes and reports; the orchestrator resumes the originating domain agent. Pressure-test these points:

1. **Department selection:** Is the selected department a hard constraint? What happens if the query clearly belongs to a different department or the selection is mistaken?
2. **Workflow recommendation:** What structured evidence must the domain agent provide to recommend a workflow? How does the orchestrator handle ambiguity, missing fields, or recommendations outside its allowed workflow policy?
3. **Single routing authority:** Are all transitions—including initial domain routing, reasoning invocation, and return to the originating domain—performed by the orchestrator? How are loops and maximum transitions bounded?
4. **Workflow state:** How does the reasoning agent persist and recover state after timeout, retry, process restart, or a colleague returning later?
5. **Authorization:** Is the user identity revalidated against the requested system and access group at execution time, rather than inferred from the conversation or recommendation?
6. **Confirmation:** Does colleague confirmation bind to the specific user, system, access group, and action payload? What if the payload changes between confirmation and submission?
7. **Retries and duplicate actions:** Are workflow steps idempotent, and is there a durable record of downstream request IDs and final fulfilment status?
8. **Success semantics:** Can the reasoning agent distinguish accepted, submitted, approved, provisioned, rejected, and failed? Does the orchestrator/domain agent communicate that precise status?
9. **Session isolation:** How is the user/session binding enforced at every service boundary? Is a correlation/session ID used only for correlation and lookup, not as authorization?
10. **AaaS responsibilities:** Which security, tracing, governance, and audit controls are centrally enforced, and which remain application responsibilities?
11. **Auditability:** Can an operator reconstruct department selection, domain assessment, orchestrator routing rationale, workflow version, confirmation, API calls, errors, and final outcome with appropriate access controls and retention?
12. **Human fallback:** How is context transferred through the orchestrator and domain agent? What happens if the live-agent platform or its routing service is unavailable, or the colleague declines escalation?
13. **Evaluation:** Are there regression tests for wrong department, missed workflow intent, false workflow recommendation, ambiguous access names, prompt injection, authorization boundaries, and downstream failures?
14. **Latency and availability:** What are the timeouts and availability budgets across this chain? Which component owns retries, circuit breaking, and graceful degradation?
15. **Outcome evidence:** Are handoff, completion, time-to-resolution, error, and user-experience metrics measured against a defined baseline and segmented by workflow?

A key principle is that the LLM may interpret and recommend, but authorization, confirmation binding, workflow transitions, idempotency, and final action status should be enforced by trusted application services. The architecture becomes risky if a workflow recommendation is treated as authorization, or if an intermediate acknowledgement is presented as proof that access was provisioned.

---

## 6) Wrap-up

**One-sentence summary:** A colleague selects a department and submits a query; the orchestrator routes it to that department’s domain agent; the domain agent may recommend a specialised workflow; the orchestrator decides whether to invoke the reasoning agent; and the reasoning agent—a Spring Boot microservice deployed as an AgentCore agent—executes the workflow and returns its outcome through the orchestrator to the originating domain agent.

**What is achieved:** The target architecture is deployed, not merely proposed. The orchestrator owns agent-to-agent routing, domain agents do not delegate to each other, the reasoning agent owns workflow state, Spring Boot supplies the full workflow capability, and AaaS handles the shared platform concerns described here.

**The central trade-off:** A seamless conversational experience and reusable department/workflow capabilities require additional agent and service boundaries. The system is sound only if routing recommendations, orchestrator decisions, workflow state, authorization, confirmation, failure semantics, and final outcomes are explicit and tested.

**[PAUSE / SENSE CHECK]**  
“Which risk would you challenge first: department/intent routing, workflow execution and retries, authorization and confirmation, or proving end-to-end fulfilment?”
