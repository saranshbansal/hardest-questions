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

15. Design an agent that triages, enriches and routes Jira tickets. What are the components, tools and failure modes?
16. RAG vs fine-tuning vs long-context prompting: how do you choose for a given customer problem?
17. How do you design retrieval over heterogeneous enterprise content (Confluence pages, Jira issues, Slack, Google Drive) with permission-aware results?
18. How do you enforce source-system permissions at retrieval time so users never see content they cannot access?
19. Chunking, embedding, hybrid search and reranking: what decisions matter most for quality, and how do you validate them?
20. How do you reduce hallucinations in an enterprise assistant, and how do you prove it worked?
21. Single agent vs multi-agent orchestration: when is the added complexity justified?
22. How do you design tool/function-calling interfaces so agents use them reliably?
23. How do you handle agent loops, runaway cost and non-terminating plans?
24. What is MCP and how would you use it to connect agents to enterprise systems? What are the security concerns?
25. How do you design human-in-the-loop checkpoints for agent actions that modify data (closing tickets, editing pages)?
26. How do you manage memory and context for long-running agent workflows?
27. How do you choose between frontier models, smaller models and open-weight models for a workload? Cost, latency, quality, data residency.
28. How do you handle model upgrades or deprecations without regressing customer behavior?
29. Explain prompt injection and indirect prompt injection via Confluence/Jira content. How do you defend against it?
30. How would you build a knowledge graph or relationship layer over work data, and what does it enable beyond vector search?
31. How do you do structured extraction from messy documents with guaranteed schema conformance?
32. How do you design for graceful degradation when the LLM provider is slow or down?
33. Latency budgets: how do you make an agentic workflow feel responsive (streaming, caching, parallel tool calls)?
34. How do you control token cost at scale without hurting quality?
35. Walk through an end-to-end architecture for a multi-tenant GenAI platform. Tenancy isolation, quotas, prompt/versioning, guardrails, observability.
36. What went wrong in your hardest production AI system, and what did you change?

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
124. How does Atlassian handle model and provider choice for customer deployments?
125. What are the biggest unsolved problems the FDE team is facing right now?
126. How does the team manage on-call, escalation and post-engagement ownership?

## Prep notes

- Map 6 to 8 real stories (your multi-tenant GenAI platform at NatWest, regulated-industry constraints, MCP/agentic tooling, mentoring) onto sections 2, 3, 6, 7 and 8. Prepare each in STAR form with a metric.
- Principal-level signal: explicit trade-offs, risk framing, and influence without authority beat a "perfect" architecture.
- Verify current Rovo features and Atlassian news right before the interview; product details change quickly.
