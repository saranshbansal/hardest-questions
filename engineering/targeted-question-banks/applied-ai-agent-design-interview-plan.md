# Applied AI System Design: "Design an Agent" Interview Plan

## What the round is
- The problem statement is not known in advance.
- It will describe a scenario that needs agents to handle a complex piece of work.
- The customer is a large enterprise.
- Three prompts will clarify what the agent must do. These are the requirements spec.
- Agent output must be customisable by persona: individual contributor (IC), stakeholder, product owner, project manager. (Sprint tracking was only an example of this.)

## Overall flow
1. Requirements and clarification (spend the most time here)
2. High-level design
3. Data pipeline
4. Evaluation

Anchor every design decision to the three prompts in the problem statement.

## Opening moves
1. Restate the scenario and the three prompts in your own words.
2. Say what is ambiguous in them.
3. Ask what success looks like for the customer. (Addition)
4. Ask what the agent may do versus only answer, and which actions need human approval. (Addition)
5. Say how you will split the time, and what you will skip.

## Requirements checklist
Numbers match the whiteboard (item 9 was empty). Starred items on the board are marked with a star.

### 1. Personas (starred)
- Break down the types of users.
- Example from the board: a scrum master wants progress on OKRs, a tech lead wants granular detail, a product owner wants unified goals.
- Persona is a first-class input. Same facts, different level of detail and format per role.

### 2. Cadence
- Weekly, daily or ad hoc.
- Which user needs what rhythm.

### 3. Integration points
- Which systems the agent reads from and writes to.

### 4. Channels (multiple)
- Dedicated website
- Embedded widget
- Slack or Teams
- Email or report

### 5. Data and modelling
- Tools already in place
- Future tools
- Data sources
- Ownership models under consideration
- Architecture and retention policy

### 6. Models
- A unified model for reliable output (reading of the board is uncertain; confirm what you meant).

### 7. Performance and scale (starred)
- Build for business-unit and organisation level
- Scalable
- Call concurrency and rate limiting
- Latency and standards (SLA, SLO)

### 8. Compliance, security, governance
- GDPR
- Data residency
- Content filtering: scoring content based on user privileges
- SSO and organisation hierarchy

### 10. Adoption
- Expected usage
- Retention percentage
- Acceptable error
- Confidence

### 11. Monitoring (starred)
- Observability

### 12. AI evals (starred)
- Test sets
- Golden set
- Regression suite
- User feedback
- Failure ratio

### 13. Responsible AI

### 14. Cost and token usage (starred)
- Avoid wasteful patterns

## How persona customisation shapes the design
- **Identity:** take the role from SSO and the organisation hierarchy, not from what the user types.
- **Output:** each persona gets its own level of detail and format; the underlying facts stay the same.
- **Permissions:** filter what the user may see before the agent answers.
- **Cadence and channel:** each persona gets its own rhythm and delivery route (items 2 and 4).

## High-level design checklist
- Entry channels and authentication
- Persona and permission resolution
- Agent that routes requests and calls tools
- Tools and integrations (item 3 and 5)
- Data pipeline: ingest, permissions metadata, freshness, retention
- Output formatting per persona
- Human approval steps where the agent changes things
- Observability and evaluation hooks

## Evaluation checklist
- Build test sets and a golden set from real, anonymised cases.
- Run a regression suite on every prompt, model or data change.
- Collect user feedback and track the failure ratio.
- Check each persona separately.

## Closing
- Summarise the design against the three prompts.
- State the trade-offs you made and what you would do next with more time.
