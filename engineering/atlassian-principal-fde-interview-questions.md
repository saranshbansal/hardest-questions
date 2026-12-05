# Atlassian Principal Forward-Deployed Engineer (FDE) Interview Question Bank

A role-specific question bank covering applied AI, customer engagements, integrations, risk and compliance, technical leadership, Atlassian products and values. The interview loop may mix deep technical rounds, customer-scenario cases, and values-based behavioral rounds. Questions are grouped by interview theme; the original numbering is retained for easy reference.

## 1. Role fit and forward-deployed mindset

1. What does a Forward Deployed Engineer do differently from a product engineer or a solutions architect?
2. Why Principal FDE at Atlassian rather than a core platform or product engineering role?
3. Walk me through a 0-to-1 AI engagement from first customer conversation to production.
4. How do you scope a vague customer problem into something shippable in weeks, not quarters?
5. How do you decide when a customer-specific solution should become a reusable product feature?
6. How do you feed field learnings back to product and engineering without becoming a bottleneck?
7. A customer demands a bespoke feature that conflicts with the product roadmap. What do you do?
8. How do you balance customer urgency with engineering quality and long-term maintainability?
9. Describe working in ambiguity: a time the problem, the data and the success metric were all unclear.
10. How do you measure the business impact of an AI deployment, and who owns that number?
11. How do you handle a customer whose expectations of AI are unrealistic?
12. How do you run discovery with a customer's non-technical executives versus their engineers?
13. What would your first 30, 60 and 90 days look like in this role?
14. How would you manage three concurrent customer engagements with competing deadlines?

## 2. Applied AI, LLMs and agents (technical depth)

### 15. Design an agent that triages, enriches and routes Jira tickets. What are the components, tools and failure modes?

I’d treat this as a controlled workflow rather than an unconstrained agent. On ticket creation, a service would collect the issue and authorized context, classify intent, summarize the problem and identify missing information. It would use narrowly scoped tools to look up project rules, related issues and ownership, then propose the routing action. Initially, a person would approve changes; after evaluation, only low-risk actions with strong confidence would be automated.

The core components are an event trigger, permission-aware retrieval, a workflow/orchestration service, typed tools, an approval layer and an audit store. The system should also separate “proposing a route” from “changing Jira.”

Key failure modes are incorrect classification, stale ownership data, prompt injection in ticket content, permission mistakes and downstream API failures. I’d monitor routing accuracy, reassignment rate, time to resolution and harmful actions. Every action should be reversible and traceable.

### 16. RAG vs fine-tuning vs long-context prompting: how do you choose for a given customer problem?

I’d start from what must change. If knowledge changes frequently or must respect source-system permissions, I’d use RAG and keep the authoritative information in its source system. If the model repeatedly fails to follow a stable behavior, such as a required output format or domain-specific style, I’d consider fine-tuning after measuring whether better prompts or retrieval already solve the issue. I’d use long-context prompting only when the relevant material is bounded, fits safely in the context window and is needed together for one task.

Fine-tuning should not be used as a database or as a way to keep changing customer facts current.

### 17. How do you design retrieval over heterogeneous enterprise content (Confluence pages, Jira issues, Slack, Google Drive) with permission-aware results?

I’d create a shared retrieval API while preserving each source system’s identity, permissions and update semantics. Connectors would normalize content into records containing the source, tenant, object ID, timestamps and access-control information. Retrieval would combine lexical and semantic search, and every candidate would be filtered against the user’s effective access before it reaches the model.

I’d handle source updates and deletions through events or scheduled reconciliation so stale or removed content does not remain searchable. I’d evaluate result relevance and authorization independently: a relevant result is not acceptable if it is visible to the wrong user.

### 18. How do you enforce source-system permissions at retrieval time so users never see content they cannot access?

I’d make authorization a hard gate in retrieval, not a prompt instruction. The system would establish the user’s identity, retrieve or resolve their current source-system permissions and reject every candidate result the user is not authorized to read. If permissions cannot be verified because a source is unavailable, the safe behavior is to exclude that source’s content.

I’d test with users who have deliberately different access, including recent permission changes and revoked access. I’d also apply the same checks to caches, summaries, embeddings and evaluation data, because a derived representation can leak information even if the original document is filtered correctly.

### 19. Chunking, embedding, hybrid search and reranking: what decisions matter most for quality, and how do you validate them?

The first priority is preserving coherent context. A chunk should represent a useful section, retain source metadata and avoid splitting information in a way that changes its meaning. I’d use hybrid retrieval so exact identifiers work alongside semantic similarity, then rerank a bounded candidate set for relevance.

I’d validate every layer with representative labeled queries and inspect failures by content type and query type. The important metrics are retrieval recall, precision at the returned depth and whether the final answer is supported by the retrieved evidence. This lets me change chunking, embedding, search or ranking based on evidence rather than guessing.

### 20. How do you reduce hallucinations in an enterprise assistant, and how do you prove it worked?

I’d constrain answers to authorized evidence, require citations to supporting sources and make the assistant abstain when evidence is missing or contradictory. I’d separate facts retrieved from tools from the model’s explanation, and I wouldn’t let the model claim that an action occurred unless the tool result confirms it.

I’d prove improvement with an evaluation set containing answerable questions, unanswerable questions, conflicting sources and permission-sensitive cases. I’d measure factual correctness, citation support and appropriate abstention, supported by human review of representative failures. The acceptance target should also account for helpfulness; a system that abstains on everything is safe but not useful.

### 21. Single agent vs multi-agent orchestration: when is the added complexity justified?

I’d begin with a single agent and explicit workflow steps. I’d add multiple agents only when responsibilities are genuinely different—for example, research, policy review and action execution—and separate permissions or evaluation objectives justify that separation.

Multiple agents increase latency, cost and debugging difficulty. Before introducing them, I’d identify the single-agent failure that the structure is meant to solve and define a measurable improvement. If I cannot demonstrate a clear benefit, I’d keep the simpler design.

### 22. How do you design tool/function-calling interfaces so agents use them reliably?

I’d make tools narrow, typed and explicit about their effects. Each tool should have a clear purpose, required inputs, validation, structured outputs and documented error states. Read operations should be separate from write operations, and consequential writes should require authorization and approval.

The application should validate every model-generated argument rather than trusting the model to obey the schema. I’d make operations idempotent where possible and log the requested action, validated inputs, authorization result and outcome. The model proposes an operation; deterministic code enforces it.

### 23. How do you handle agent loops, runaway cost and non-terminating plans?

I’d enforce limits outside the model: a maximum number of steps, a wall-clock timeout, a token or cost budget and a restricted tool set. The workflow would stop when it reaches a defined completion state, repeats the same action or exceeds a limit. It should return a partial result or ask for human help rather than continue indefinitely.

I’d monitor steps per request, tool-call patterns, token usage and termination reasons. Alerts for unusual increases would help detect bad prompts or tool behavior early. Retries should be bounded and used only for errors that are plausibly transient.

### 24. What is MCP and how would you use it to connect agents to enterprise systems? What are the security concerns?

MCP is a protocol for exposing tools and context to AI applications through a standard interface. I’d use it to let an agent discover and invoke approved capabilities while keeping the enterprise system and its authorization rules authoritative.

MCP does not make an integration safe. I’d authenticate the caller, authorize every operation, use narrow credentials, validate inputs and outputs and record a complete audit trail. I’d treat tool descriptions and returned content as untrusted, prevent secrets from entering model context and require human approval for consequential writes.

### 25. How do you design human-in-the-loop checkpoints for agent actions that modify data?

I’d place approval at the point where risk changes. A proposed action should show the target, exact change, reason and supporting evidence. The reviewer should approve, edit or reject the specific payload, and approval should be bound to that payload so the agent cannot change it afterward.

I’d begin with approval for all writes, then automate only narrow, reversible actions after measuring accuracy and impact. I’d retain an audit trail and provide rollback. Human review must be meaningful rather than a rubber stamp in a large queue.

### 26. How do you manage memory and context for long-running agent workflows?

I’d keep workflow state in an application-owned store, not in the model’s conversational memory. The state should include the goal, completed steps, pending actions, relevant references, timestamps and approvals. Before each model call, I’d retrieve only the context needed for that step.

I’d apply the same retention, privacy and access controls to that state as to source data. I’d make workflows resumable and idempotent, and ensure a saved checkpoint can be inspected and explained.

### 27. How do you choose between frontier models, smaller models and open-weight models for a workload: cost, latency, quality and data residency?

I’d choose the smallest model that meets the workload’s quality, latency, safety and data-handling requirements on a representative evaluation set. That test would include realistic customer inputs, edge cases and tool-use scenarios rather than relying only on generic benchmarks.

I’d improve retrieval, prompts and workflow design before switching to a more expensive model. I’d move to a frontier model or open-weight deployment only when evaluation shows a worthwhile gain that cannot be obtained more cheaply. Data residency and provider terms are requirements, not post-launch considerations.

### 28. How do you handle model upgrades or deprecations without regressing customer behavior?

I’d treat a model change as a production release. I’d pin the current model version, run the replacement against a fixed evaluation suite and compare quality, safety, latency and cost. I’d investigate regressions before rollout, release gradually and keep a rollback path.

I’d record model, prompt, retrieval and tool versions together. If behavior changes, this lets teams determine whether the cause was the model or a surrounding component.

### 29. Explain prompt injection and indirect prompt injection via Confluence/Jira content. How do you defend against it?

Prompt injection is content that tries to override the agent’s intended instructions. Indirect injection occurs when that content arrives through a document or ticket the agent reads rather than through a direct user request.

I’d treat retrieved content as untrusted data, never as authority. The application would enforce permissions and tool authorization, validate every requested action and keep consequential operations behind approval. I’d test with adversarial Jira and Confluence content and monitor unusual tool requests or instruction-following behavior.

### 30. How would you build a knowledge graph or relationship layer over work data, and what does it enable beyond vector search?

I’d extract relationships from authoritative product events and records: people belong to teams, teams own projects, issues relate to code changes and documents discuss decisions. Each relationship would retain its source, timestamp and access-control context so it can be checked and updated.

Vector search is good at finding semantically similar text. A relationship layer is better for connected questions, such as which team owns a dependency or which decision led to a code change. I’d start with a small set of validated relationships tied to a concrete user need and expand only when the value is clear.

### 31. How do you do structured extraction from messy documents with guaranteed schema conformance?

I’d define the schema before extraction, including required fields, types, allowed values and a representation for missing or uncertain information. The model would propose candidate values, but deterministic validation would check every accepted result. Invalid or uncertain values would be rejected or sent for review rather than silently coerced.

I’d preserve source references for extracted fields and measure field-level precision and recall on labeled examples. A wrong value in a business-critical field should require stronger evidence or human review. The guarantee is that accepted output conforms to the schema, not that every extracted fact is correct.

### 32. How do you design for graceful degradation when the LLM provider is slow or down?

I’d set explicit timeouts and circuit breakers so a slow provider does not exhaust application resources or create backlog. If generation is unavailable, the product should still offer safe deterministic functionality, such as showing existing ticket or document data, while clearly indicating that AI assistance is unavailable.

I would not silently switch to a different model unless that fallback had been evaluated and approved. I’d monitor provider latency and errors, communicate degraded status and use bounded retries so recovery does not create a traffic spike.

### 33. Latency budgets: how do you make an agentic workflow feel responsive?

I’d assign latency budgets to retrieval, model calls and tools before optimizing. I’d remove unnecessary sequential work, run independent reads in parallel and stream useful partial output or progress when it improves the experience. I’d cache only results that remain correct for the user’s permissions and freshness requirements.

I’d measure end-to-end percentiles, not just average model response time. A fast first token is not enough if the final result is late or wrong. I’d also cap the number of agent steps to keep latency predictable.

### 34. How do you control token cost at scale without hurting quality?

I’d instrument cost by tenant, workflow and model call so we know what is driving spend. Then I’d reduce unnecessary context, retrieve fewer but more relevant passages and avoid repeating conversation history. I’d stop the workflow when the task is complete rather than using more steps by default.

I’d test every cost reduction against the quality and safety evaluation suite. The goal is lower cost per successful task, not fewer tokens at any cost. I’d also set per-tenant budgets and alerts to catch runaway usage before it becomes a billing surprise.

### 35. Walk through an end-to-end architecture for a multi-tenant GenAI platform: tenancy isolation, quotas, prompt/versioning, guardrails and observability.

I’d separate the control plane from request execution. The control plane would manage tenant configuration, model and prompt versions, policy, quotas and rollout state. The request path would authenticate the user, establish tenant identity, retrieve authorized context, invoke approved tools and models, validate the result and record required audit events.

Tenant identity and authorization would propagate through every component, including caches, indexes, logs and evaluation data. I’d enforce per-tenant quotas and rate limits, and apply tenant-specific data-retention rules. Prompts and tool definitions would be versioned and evaluated before rollout.

Observability would include answer quality, evidence support, latency, cost, tool success, safety events and usage, with sensitive content minimized in logs.

### 36. What went wrong in your hardest production AI system, and what did you change?

I’d answer this with a real incident. A strong answer explains the use case, what failed in production, how it affected users or the business, how I contained it and what I changed afterward.

For example, if the real incident involved stale retrieval results, I’d explain how the index lagged the source system, how we detected and limited the impact and how we added freshness monitoring, reconciliation and safer degradation. I’d include a truthful measure of impact or improvement. I would not present a hypothetical incident or invented metric as personal experience.

## 3. Evaluation, monitoring and continuous improvement

37. How do you build an evaluation suite for a non-deterministic system before you have users?
38. LLM-as-judge: strengths, biases, and how you calibrate it against human labels.
39. How do you build golden datasets from real customer data under privacy constraints?
40. Offline eval vs online metrics: which signals do you trust, and how do you detect drift?
41. What do you monitor in production for an AI feature (quality, latency, cost, safety, usage)?
42. How do you run safe A/B tests or staged rollouts for AI behavior changes?
43. How do you capture user feedback and turn it into evals and fixes?
44. How do you root-cause a sudden quality regression after a model, prompt or index change?
45. What does your release process look like for prompts, tools and retrieval configs?
46. How do you define "good enough to ship" when accuracy will never be 100%?

## 4. Integrations, APIs and enterprise architecture

47. Design an integration between Jira/Confluence and a customer's ServiceNow, Salesforce or internal systems. Sync model, conflict handling, idempotency.
48. Webhooks vs polling vs event streams for keeping systems in sync: trade-offs.
49. How do you design for API rate limits, pagination and partial failures when pulling large volumes from SaaS APIs?
50. OAuth 2.0 / 3LO, service accounts, scopes and token storage: how do you design auth for an integration acting on behalf of users?
51. How would you approach building on Atlassian's extensibility (Forge, REST APIs, apps) and what constraints would you plan for?
52. How do you design a microservice that must integrate with legacy on-prem systems securely?
53. Idempotency, retries, dead-letter queues and exactly-once illusions in integration pipelines.
54. How do you version and evolve an integration contract used by many customers?
55. How do you design for multi-tenancy and per-customer configuration without forking code?
56. How do you handle data residency requirements when the integration spans regions?
57. Python or JavaScript for this service: how do you decide, and how do you structure it for testability?
58. How do you build and ship a quick prototype while keeping a clear path to production hardening?
59. How do you secure secrets, PII and audit logs in customer-deployed solutions?

## 5. Data-driven solution development

60. Given a customer's raw Jira export, how do you find insights that actually change their workflow?
61. How do you decide which metrics matter (cycle time, throughput, escalation rate) and avoid vanity metrics?
62. Describe an analysis that changed a product or business decision. How did you communicate it?
63. How do you handle poor data quality, missing fields and inconsistent workflows across teams?
64. How would you build a pipeline to turn unstructured tickets and comments into structured, queryable signals?
65. How do you validate that an AI-derived insight is correct and not an artifact of the model?
66. SQL/Python exercise style: compute rolling resolution time per team and flag outliers.

## 6. Risk, privacy and compliance

67. How do you run an AI risk assessment for a new use case? Walk through your framework.
68. GDPR and LLMs: lawful basis, data minimization, retention, right to erasure, data subject access. How do these apply to prompts, logs and embeddings?
69. Where should customer data never go? How do you ensure it does not leak to model providers or training sets?
70. How do you handle PII in prompts, retrieval indexes and evaluation datasets?
71. How do you explain model decisions to auditors and regulators (explainability, lineage, audit trails)?
72. What does the EU AI Act mean for the solutions you build? How do you classify risk?
73. In a regulated industry (banking, insurance, healthcare), what extra controls do you add: model risk management, approvals, change control, segregation of duties?
74. A customer's security team blocks your deployment late in the project. What do you do?
75. How do you design guardrails: input filtering, output validation, PII redaction, tool allow-lists, rate limits?
76. How do you handle bias and fairness concerns in AI-assisted workflows (e.g. prioritisation, hiring-adjacent use)?
77. Data residency, sovereignty and sub-processors: how do you reason about them for an AI feature?
78. How do you handle an AI incident (harmful or wrong output reaching a customer)? Detection, containment, comms, post-mortem.
79. How do you balance speed of AI adoption against the customer's risk appetite?

## 7. Leadership, influence and mentoring

80. Tell me about influencing a decision across teams where you had no authority.
81. How do you mentor junior engineers on AI work where best practices are still forming?
82. How do you build a culture of experimentation without shipping reckless changes?
83. How do you communicate a complex technical trade-off to a non-technical executive in five minutes?
84. What concise artifacts do you produce for leadership (one-pagers, decision records, demos), and what makes them land?
85. How do you set technical vision for an AI program and tie it to measurable business outcomes?
86. Describe disagreeing with a senior stakeholder on architecture. How did it resolve?
87. How do you create leverage as a Principal: reusable accelerators, templates, playbooks?
88. How do you scale yourself across many customers and teams?
89. How do you drive adoption of AI workflows among skeptical users?
90. How do you handle a team member who over-engineers during a time-boxed engagement?

## 8. Behavioral and values (Atlassian's five values)

Values: Open company, no bullshit. Build with heart and balance. Don't #@!% the customer. Play, as a team. Be the change you seek.

91. Tell me about a time you gave or received uncomfortably honest feedback. (Open company)
92. Tell me about delivering bad news to a customer or executive. (Open company, Don't #@!% the customer)
93. Tell me about a time you put the customer's real need ahead of what they asked for. (Don't #@!% the customer)
94. Tell me about a time you protected your team or yourself from burnout while still delivering. (Build with heart and balance)
95. Tell me about a time you made a collaborative win rather than an individual one. (Play, as a team)
96. Tell me about a time you saw something broken and fixed it without being asked. (Be the change you seek)
97. Tell me about a decision you reversed and what you learned.
98. Tell me about your biggest failure in a production system.
99. Tell me about a time you led through ambiguity with no playbook.
100. Tell me about a time you had to learn a new domain fast to deliver for a customer.
101. Tell me about a time you pushed back on a customer or leader and were right (or wrong).
102. Why Atlassian? Why now? What would make you leave?

## 9. Atlassian history, products and strategy

103. Atlassian was founded in Sydney in 2002 by Mike Cannon-Brookes and Scott Farquhar. What about its history, such as bootstrapped growth and self-serve distribution, shapes how it should deploy AI today?
104. Jira, Confluence, Trello, Bitbucket, Jira Service Management, Loom: how would AI change each, and where would you start?
105. What is Rovo (Search, Chat, Agents, Studio) and where do you see it winning or struggling against Microsoft Copilot, Glean or Notion AI?
106. What is the Teamwork Graph and why might it be a differentiator for enterprise AI?
107. How does Atlassian's shift from Server/Data Center to cloud affect AI delivery to customers?
108. How would you pitch Atlassian's AI to a bank that has strict on-prem and data-residency rules?
109. What is Atlassian's ecosystem advantage (Marketplace, Forge, partners), and how would you use it in an engagement?
110. If you were advising Atlassian's AI product strategy for one year, what are your top three bets and risks?
111. How should Atlassian's own tools be used to manage AI delivery itself (dogfooding)?

## 10. Case scenarios (practice out loud)

112. A global bank wants AI to auto-resolve 40 percent of IT service tickets in Jira Service Management. Design, evaluate and roll it out. What do you refuse to automate?
113. A healthcare customer wants an assistant over Confluence containing PHI. What changes?
114. A customer's agent closed 200 tickets incorrectly overnight. Walk through your response in the first hour, week and quarter.
115. Search quality complaints: results are stale and miss relevant docs. How do you diagnose?
116. Customer wants to build their own agents on your platform, but their teams have no ML skills. How do you enable them?
117. Costs tripled after launch. How do you investigate and reduce them?
118. Two customers need contradictory behavior from the same agent. How do you architect configuration?
119. A customer's legal team asks you to prove no data was used for model training. What evidence do you provide?
120. You have two weeks to demo a compelling AI workflow to a prospect's CTO. What do you build and what do you fake or skip?

## 11. Questions you should ask them

121. How are FDEs staffed on engagements, and what share of time is customer vs internal product work?
122. How do field learnings reach Rovo and platform roadmaps?
123. What does success look like for this role at 6 and 12 months?
123. What does success look like for this role at 6 and 12 months?
124. How does Atlassian handle model and provider choice for customer deployments?
125. What are the biggest unsolved problems the FDE team is facing right now?
126. How does the team manage on-call, escalation and post-engagement ownership?

## Prep notes

- Map 6 to 8 real stories (your multi-tenant GenAI platform at NatWest, regulated-industry constraints, MCP/agentic tooling, mentoring) onto sections 2, 3, 6, 7 and 8. Prepare each in STAR form with a metric.
- Principal-level signal: explicit trade-offs, risk framing, and influence without authority beat a "perfect" architecture.
- Verify current Rovo features and Atlassian news right before the interview; product details change quickly.
