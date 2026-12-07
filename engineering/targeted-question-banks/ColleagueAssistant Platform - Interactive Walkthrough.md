# ColleagueAssistant and ColleagueAssistantWorkflows

## 1. Purpose

ColleagueAssistant is the conversational entry point for colleagues across the web and mobile surfaces. It helps colleagues find answers and complete department-specific requests, especially access requests.

The architecture uses:

- A mandatory department selection in the user interface.
- An orchestrator agent that owns routing.
- Department-specific domain agents that assess and answer domain requests.
- A reasoning agent, deployed on AWS AgentCore, that runs the specialised colleague-assistance workflows.
- A Spring Boot microservice behind the reasoning agent that provides the complete workflow capability.
- Agent as a Service (AaaS) for shared security, observability, governance, and platform controls.

This is the achieved architecture, not a proposed target state.

## 2. Architecture flow

```mermaid
sequenceDiagram
    actor User as Colleague
    participant UI as Web or mobile surface
    participant O as Orchestrator agent
    participant D as Selected domain agent
    participant R as Reasoning agent
    participant SB as Spring Boot workflow service
    participant S as AD / SLX / Workday / access system

    User->>UI: Select department and submit query
    UI->>O: Department, query, user/session and correlation context
    O->>D: Route to the selected domain agent

    alt Domain question only
        D-->>O: Answer
        O-->>UI: Return answer
    else Workflow may be required
        D-->>O: Structured workflow assessment
        Note over D,O: Domain agent assesses; orchestrator decides

        opt Orchestrator selects a workflow
            O->>R: Invoke reasoning agent with session context
            R->>SB: Start versioned workflow
            SB->>S: Resolve system and access details
            S-->>SB: Lookup result
            SB-->>R: Workflow status and confirmation requirement
            R-->>User: Ask colleague to confirm
            User-->>R: Confirm or amend
            R->>SB: Submit confirmed workflow
            SB->>S: Create access request
            S-->>SB: Submitted / rejected / provisioning status
            SB-->>R: Final workflow result
            R-->>O: RESOLVED, NEEDS_INPUT, FAILED, or HUMAN_FALLBACK
            O->>D: Resume originating domain agent with outcome
            D-->>O: Colleague-facing response
            O-->>UI: Return response
        end
    end

    alt Reasoning workflow cannot resolve the request
        R-->>O: HUMAN_FALLBACK or CLOSED
        O->>D: Return fallback outcome
        D-->>UI: Offer live-agent connection or close request
    end
```

### Routing responsibility

The orchestrator is the only component that changes agent responsibility:

1. Department selection is sent to the orchestrator.
2. The orchestrator routes the request to the selected domain agent.
3. The domain agent answers directly or assesses whether a workflow is required.
4. The domain agent returns a structured workflow assessment to the orchestrator.
5. The orchestrator decides whether to invoke the reasoning agent.
6. The reasoning agent executes the workflow and returns a structured result to the orchestrator.
7. The orchestrator resumes the originating domain agent so the colleague continues in one conversation.

Domain agents do not delegate to other domain agents. The reasoning agent does not directly call or route control to a domain agent.

## 3. Component responsibilities

| Component | Responsibility |
|---|---|
| **Web/mobile surface** | Captures the required department, query, and colleague action. |
| **Orchestrator agent** | Owns routing, applies intent and workflow-routing policy, and controls handoffs. |
| **Domain agent** | Handles department-specific knowledge and returns a workflow assessment when relevant. |
| **Reasoning agent on AgentCore** | Coordinates the specialised workflow and returns typed outcomes. It is an agent interface, not the workflow engine. |
| **Spring Boot workflow service** | Owns workflow state and execution, versions and executes workflows and prompts, provides step-level traces and an isolated execution environment, enforces confirmation and business rules, and connects to enterprise systems. |
| **AaaS** | Provides shared security, governance, identity, observability, networking, and operational controls. |
| **Downstream systems** | Authoritatively confirm their lookup and fulfilment results. |

### Why Spring Boot and AgentCore are both required

Bedrock Agents alone cannot reliably implement the workflow depth or deterministic transitions required here. The reasoning agent is therefore deployed on AWS AgentCore as a Spring Boot microservice.

- **AgentCore** hosts and operates the reasoning agent.
- **Spring Boot** implements versioned workflows, workflow state, prompts, isolated execution, deterministic controls, step traces, retries, and enterprise integrations.

Agent as a Service adds consistent platform controls around these components. AWS Step Functions is not required for this design because the workflows are short and the Spring Boot service already provides the complete workflow-management and execution capability, including administration and versioning.

## 4. Representative access-request flow

A colleague selects Technology and asks for access to a system:

1. The orchestrator routes the request to the Technology domain agent.
2. The domain agent identifies that an access workflow may be required and returns a structured workflow assessment to the orchestrator.
3. The orchestrator invokes the reasoning agent.
4. The reasoning agent starts the appropriate versioned Spring Boot workflow.
5. The workflow resolves the requested system and access group using authoritative data.
6. The colleague receives a clear read-back and confirms the exact action.
7. Spring Boot submits the request to the access-request system and records every step.
8. The reasoning agent returns one of:
   - `RESOLVED`
   - `NEEDS_INPUT`
   - `FAILED`
   - `HUMAN_FALLBACK`
9. The orchestrator resumes the Technology domain agent with that result.
10. The domain agent explains the outcome or offers live-agent/close options.

## 5. Required workflow outcomes

The orchestrator only receives typed outcomes:

| Outcome | Meaning |
|---|---|
| `RESOLVED` | The downstream system confirmed the requested action. |
| `NEEDS_INPUT` | The workflow requires more colleague or domain information. |
| `FAILED` | The workflow could not complete safely or after the defined retries. |
| `HUMAN_FALLBACK` | The workflow is unresolved and live-agent support is appropriate. |
| `CLOSED` | The request was closed by the colleague or a workflow policy. |

An intermediate response such as “submitted” must not be described as resolved until the authoritative downstream system confirms the final status.

## 6. Controls and failure handling

- Workflow state belongs to the Spring Boot workflow service.
- Session and correlation IDs are bound to the colleague session and used across agent and workflow traces.
- The workflow revalidates the colleague identity and requested action before submission.
- Colleague confirmation binds to the specific system, access group, user, and action payload.
- Mutating workflow operations are idempotent.
- The workflow service records workflow and prompt versions, each step, decisions, failures, confirmations, downstream request IDs, and final status.
- Platform traces and the workflow audit trail are correlated by the same session/correlation ID.
- A downstream timeout or rejection produces `NEEDS_INPUT`, `FAILED`, or `HUMAN_FALLBACK`; it is never silently reported as resolved.
- If the workflow cannot resolve the request, the orchestrator returns control to the domain agent, which offers live-agent or close options.
- AaaS provides the shared security, network, identity, observability, and governance envelope. Workflow-specific authorization and outcome reporting remain the responsibility of the workflow service.

## 7. Evaluation

The architecture is validated by measuring:

- Correct routing and workflow-selection accuracy.
- Workflow completion and downstream fulfilment success.
- Human-fallback and live-agent success rates.
- Time to resolution.
- Duplicate and rejected requests.
- Wrong department or intent routing.
- Confirmation and authorization errors.
- Session leakage or cross-session workflow access.
- Workflow retry, timeout, and recovery behavior.

Tests should cover normal access requests, ambiguous access names, wrong department selections, missed workflow assessment, prompt and tool failures, duplicate confirmations, downstream outages, and live-agent handoff failure.
