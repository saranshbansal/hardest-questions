# Principal FDE Walkthrough: Automated Incident Triage and Jira Workflow

Scenario: an agent picks up server errors from the application's observability stack, logs an incident with full context and timestamps, assigns it to the right group, opens a Jira ticket on the incident board, and notifies the group's distribution list with the incident number and Jira link.

## How to use this walkthrough

- It is written as a first-person script following your plan: requirements, high-level design, data pipeline, evaluation, operations.
- Volumes and targets are **assumptions I state aloud** and invite the interviewer to correct. They are starting values, not facts.
- **\[PAUSE\]** marks a deliberate stop to invite questions, with prepared answers for the likely ones.
- Speaking plan is 38 minutes. The other 7 are reserved for questions, so if you are interrupted, drop depth, not structure.

| Minutes | Segment | Plan item |
| --- | --- | --- |
| 0 to 4 | Frame the problem, success measures | Opening |
| 4 to 14 | Requirements and clarification | Items 1 to 8 |
| 14 to 16 | **PAUSE 1** |  |
| 16 to 28 | High-level system design | HLSD |
| 28 to 31 | **PAUSE 2** |  |
| 31 to 36 | Data pipeline | Data |
| 36 to 41 | Evaluation and rollout | Items 10, 12 |
| 41 to 44 | Operate: monitoring, responsible AI, cost | Items 11, 13, 14 |
| 44 to 45 | Close: trade-offs and next steps | Close |

## 1. Frame the problem (0 to 4 minutes)

"Let me restate the problem to check I have it right. When the application throws server errors, the observability stack sees them. I need an automated flow that does three things: log an incident with full context and timestamps and assign it to the correct assignment group; open a Jira ticket on the incident board carrying that same context; and tell the group's distribution list that a new incident exists, with the incident number and a link to the Jira ticket.

Before designing, here is how I see it. Detecting the error is a solved, deterministic problem: the observability stack already does it through alert rules. The hard parts are different. First, noise: one bad deploy can fire thousands of alerts, and I must not create thousands of incidents. Second, ownership: choosing the right assignment group correctly, every time. Third, correctness across three systems: an incident, a Jira ticket and an email must stay consistent even when one of them fails halfway. Fourth, trust: on-call engineers will ignore this within a week if it is noisy or wrong.

So my position is: the backbone is a deterministic, durable workflow. An LLM does narrow, bounded work inside it, mainly turning raw evidence into a readable summary. And if the LLM is down, incidents are still created. I would call that an agent-assisted workflow, not an autonomous agent, and I will explain where I draw that line.

Success measures I would propose, which you can adjust:

- Time from first error to incident created under 2 minutes at p95 for P1 and P2.
- Assignment correct at least 90 percent of the time, measured as incidents not reassigned.
- Duplicate incidents under 2 percent.
- Zero silently lost alerts.
- On-call engineers rate the context useful in a feedback sample."

## 2. Requirements and clarification (4 to 14 minutes)

"I will go through eight areas. For each I will say what I would ask, what I am assuming, and what it means for the design. Please correct my assumptions."

### 2.1 Personas

- **I would ask:** who reads these outputs and what do they need?
- **I assume:** the on-call engineer or SRE (needs actionable detail fast), the service owner or engineering manager (wants accurate ownership and patterns), the incident manager (wants severity, timeline and SLA fields), and business stakeholders (want impact in plain language, usually through a digest, not per incident).
- **Design implication:** one underlying incident record, rendered three ways. The incident platform gets structured fields. Jira gets the full technical context. The DL email gets a short, scannable summary. The facts are identical; the level of detail differs by persona.

### 2.2 Cadence

- **I assume:** event-driven and real time for creation and notification. Plus an optional daily digest for owners and managers showing incident counts, top services and agent quality, which I would defer to phase 2.
- **Implication:** no polling of logs. The trigger is an alert event, not a scheduled scan.

### 2.3 Integration points

- **I would ask:** which systems exactly, and which have APIs?
- **I assume:** the observability stack (alert webhooks plus read APIs for logs, traces and metrics, with OpenTelemetry in the services); a service catalog or CMDB holding ownership; an incident platform with a REST API (I will call it ServiceNow-style, since "assignment group" is its term, but the design does not depend on the product); Jira with a project and board for incidents; an email gateway; a deployment or change feed; a secrets store and service accounts.
- **Implication:** every integration sits behind a thin client with its own timeouts, retries, rate limits and circuit breaker, so I can swap one without touching the workflow.

### 2.4 Channels

- **I assume:** output channels are the incident platform, Jira, and DL email. There is no chat interface in version 1, because nobody is asking the agent questions; it reacts to events.
- **Implication:** I would not build a conversational UI now. Slack or Teams notification and a Q&A interface are natural phase 2 additions, and the design leaves room for them.

### 2.5 Data and modelling

- **I would ask:** where does ownership live, what is the incident schema, and who owns the agent and the mappings?
- **I assume:** ownership exists in the CMDB or service catalog as a mapping from application service to support group; every production service has one. If it does not, that is the first thing to fix, and I would say so.
- **Implication:** I do not invent a routing table. I use the ownership source the organisation already maintains, and measure how often a service has no mapping.

### 2.6 Models

- **I assume:** one small or mid-size model hosted in region, used for three things: summarising the evidence, suggesting a severity note, and a fallback owner suggestion when the catalog has no mapping. Structured JSON output, a pinned model version, no fine-tuning.
- **Implication:** model quality only affects how readable the summary is, not whether the incident is created or who gets it, because those are rule-driven. That limits the blast radius of a bad model output.

### 2.7 Performance and scale

- **I assume:** about 300 services; roughly 2,000 raw error alerts a day in normal operation collapsing to about 100 incidents; during a bad outage a storm of around 10,000 alerts in 10 minutes. Targets: P1 and P2 incident created within 2 minutes at p95, DL notified within 1 minute after that.
- **Implication:** the dominant scale problem is the storm, not steady load. I need queueing, deduplication and per-downstream rate limiting. ServiceNow-style and Jira APIs have limits, so the agent must be the one that backs off.

### 2.8 Compliance, security, governance

- **I assume:** a regulated environment: logs can contain personal data, data must stay in region, every action needs an audit trail.
- **Implication:** redact personal data before anything reaches the LLM, Jira or email; use dedicated service accounts with least privilege (create incident, create Jira issue in one project, send mail, read observability, and nothing else); record who or what did what and when; keep only the data needed, with retention following policy. Log content is attacker-influenced text, so I treat it as untrusted input to the model.

### 2.9 What the agent may do

- **I would ask:** may it create incidents on its own, or must a person approve each one?
- **I assume:** creating an incident, a Jira ticket and an email is low risk and reversible, so it runs automatically with dedupe and a kill switch. It cannot close, reassign after creation, or change severity of existing incidents in version 1.
- **Implication:** the permission set is small by design.

### &#91;PAUSE 1\] (14 to 16 minutes)

"That is the requirements picture. Before I go into the design, is there anything you want to change in these assumptions, or any area to go deeper on?"

**Prepared answers for likely interruptions**

*Why an agent at all? A rules engine could do this.* "Mostly it can, and the design admits that: creation, assignment and notification are deterministic. The LLM adds value in one place: turning raw stack traces, error counts, traces and deploy events into a summary a tired on-call engineer can act on in 20 seconds. If you removed the LLM, the workflow would still work with a templated description. That is the test I use for whether AI belongs in a step."

*How does it know the right assignment group?* "From the ownership data the organisation already maintains, keyed on the service name carried in the telemetry. If the mapping is missing, it falls back to similar past incidents, and finally to a default triage group with a signal to the service owner to fix the mapping. I measure the unmapped rate. I do not guess silently."

*What about alert storms?* "Handled by deduplication and correlation before any incident is created. I will walk through it in the design."

## 3. High-level system design (16 to 28 minutes)

### 3.1 Principles

"Three principles drive everything.

1. **Deterministic backbone.** Detection, deduplication, ownership, severity and every write are rules and code.
2. **The LLM enhances; it is never a dependency.** It has no tools and no write access. If it fails, a template is used.
3. **Every write is idempotent and resumable.** The workflow can be retried or resumed from the failed step without creating duplicates."

### 3.2 Architecture

```
Observability stack (alert rules)
        | signed webhook
        v
[Ingestion API] -> [Queue] -> [Normalizer] -> [Dedup + correlation] <-> [State store]
                                                      | new incident, or update to existing
                                                      v
                                         [Enrichment, read-only] -> logs, traces, metrics APIs, deploy feed
                                                      v
                                         [Ownership resolver] -> CMDB / service catalog
                                                      v
                                         [LLM summariser, no tools]
                                                      v
                                  [Policy + validation: severity, schema, redaction]
                                                      v
          [Durable workflow: create incident -> create Jira -> link back -> notify DL]
                                                      |
                           Incident platform API | Jira API | Email gateway

Every step: audit log, OpenTelemetry trace, metrics, dead-letter queue
```

### 3.3 The flow, step by step

**Step 1: Ingest.** "Alert rules in the observability stack send a signed webhook. I authenticate it, validate the shape, and put it on a queue straight away. The queue gives me durability: if everything downstream is down, I lose nothing, and the ingestion API stays fast."

**Step 2: Normalise.** "Different tools send different payloads. I map each into one canonical event: service name, environment, error class, endpoint, alert time, severity hint, and links back to the source. Everything downstream only knows the canonical form."

**Step 3: Deduplicate and correlate.** "This is where storms are tamed. I compute a fingerprint from service, environment, error class and endpoint. A state store holds the open incident for each fingerprint. If a fingerprint already has an open incident, I do not create another: I append an update (a count and a last-seen time) to the existing one. If related services fail at the same moment, I use the service dependency map to link them under one parent incident instead of opening ten. I also suppress alerts during maintenance windows and ignore non-production environments. And there is a circuit breaker: if incident creation exceeds a set rate, I stop creating and raise a single 'alert storm' incident for humans, rather than flooding the incident platform."

**Step 4: Enrich, read-only.** "For a new incident I gather evidence through read-only tools: a few sample errors with stack traces, trace IDs and links, error rate for the last 30 minutes, recent deployments or config changes in the last two hours, related alerts, health of direct dependencies, and the runbook link. Everything is size-capped. Personal data is redacted at this stage, before it goes anywhere else."

**Step 5: Resolve ownership.** "Deterministically: service name to application service in the CMDB to its support group, and I verify the group exists and is active. Fallback chain: similar past incidents, then the default triage group."

**Step 6: Summarise with the LLM.** "The model receives the structured evidence bundle, not raw logs, and returns JSON: a title, a summary of what is failing, where, since when and what evidence shows the impact, and a confidence value. It may mention a suspected cause only when a rule found a correlation, such as a deployment shortly before the first error, and it must label it as 'possible'. The output is schema-validated. Any claim must reference evidence I supplied."

**Step 7: Validate and apply policy.** "Severity comes from rules: error rate, whether the service is customer-facing, and its tier in the catalog. The model's severity opinion is recorded as a note and does not decide in version 1. I check that required fields are present, timestamps are valid, and text is sanitised."

**Step 8: Durable workflow.** "Four ordered actions run in a durable workflow engine, for example AWS Step Functions or Temporal, so each step has retries, timeouts and a recorded state:

1. **Create the incident** with full context, timestamps and the assignment group. Idempotency key: the fingerprint plus a time bucket, stored in the platform's correlation field. I get back the incident number.
2. **Create the Jira issue** on the incident project with the incident number, structured description, labels, components, priority and links. Jira has no native idempotency key, so before creating I search for an issue already carrying that incident number or fingerprint, and I serialise by fingerprint so two workers cannot race.
3. **Link back:** write the Jira key and URL onto the incident as a work note, so both records point to each other.
4. **Notify the DL:** an email with incident number, severity, short summary, first-seen time, and links to the incident, the Jira ticket, the dashboard and the runbook. The DL address is looked up from the assignment group record."

**Timestamps.** "I record four, all in UTC with ISO-8601: `first_seen` (earliest error in the window), `detected_at` (the alert fired), `incident_created_at` (from the platform), and `last_updated`. Showing them together exposes detection delay and lets us measure the whole pipeline."

### 3.4 How this maps to your three requirements

1. **Log incident and assign to the assignment group:** steps 3 to 5 and workflow action 1.
2. **Open a Jira ticket with full context, tagged to the incident board:** workflow action 2. A board shows issues according to its filter query, so I confirm the board's filter picks up my project, issue type and labels. A ticket that exists but does not appear on the board is a classic miss.
3. **Notify the DL with incident number and Jira link:** workflow action 4, which deliberately runs after the Jira ticket exists so the link is real.

### 3.5 Failure handling

"Transient errors retry with exponential backoff and jitter, honouring rate-limit responses. The workflow records state after each step, so if Jira creation fails after the incident was created, the workflow resumes at the Jira step. It does not start again and cannot create a second incident. I decided on a time limit: if the Jira step has not succeeded within a few minutes for a P1 or P2, the DL is notified anyway with the incident number and a line saying the Jira link will follow, and a second email is sent when it exists. For permanent failures, the message goes to a dead-letter queue, the platform team is paged, and a raw notification with the unprocessed alert goes to the DL, so a human is never left in the dark. If the incident platform is down, alerts wait on the queue and a fallback notification goes out directly."

### 3.6 Key decisions and trade-offs

- **Alert-driven, not log-scanning.** Scanning raw logs with an LLM would be slow, expensive and noisy. Alert rules and SLOs already encode what counts as an error. The trade-off is that detection quality is only as good as the alert rules, which I would review with owners.
- **One workflow, not multiple agents.** There is one LLM step. I would only split into several agents if actions needed different permissions or ran in parallel. Here a multi-agent design adds hand-offs and failure points for no benefit.
- **Incident first, then Jira, then notify.** Jira needs the incident number, and the notification needs both. The cost is a longer critical path; I accept it because consistency matters more than shaving seconds, and the time limit above bounds the delay.
- **Automatic creation with a kill switch.** No per-incident approval, because humans in the loop here would slow incident response. Safety comes from deduplication, a small permission set, staged rollout and a switch that stops creation instantly.
- **One-way create and link in version 1.** Keeping status synchronised both ways between incident and Jira is a real feature with conflict rules. I would do it later, and say plainly that until then the two systems can drift on status.

### &#91;PAUSE 2\] (28 to 31 minutes)

"That is the core design. Where would you like me to go deeper: deduplication, ownership, the workflow and failure handling, or the LLM step?"

**Prepared answers**

*What if the fingerprint groups unrelated errors, or splits one problem into many?* "Both happen. Too coarse a fingerprint hides a second problem inside an open incident; too fine creates duplicates. I start conservative, using service, environment, error class and endpoint, then tune it by replaying three months of historical alerts against the incidents people actually created, and measuring grouping precision and recall. The update appended to an open incident also lists distinct error signatures, so a new one is visible."

*What if an open incident for that fingerprint was already resolved, and the error returns?* "The fingerprint's open incident is closed in the state store when the platform marks it resolved. A recurrence within a short window opens a new incident that links to the previous one and is tagged as a repeat, because recurrence is itself important information."

*What stops the LLM hallucinating a root cause?* "It never gets to decide anything, it only sees evidence I fetched, it must reference that evidence, causes are labelled 'possible' and only come from rule-based correlations, and I measure faithfulness in evaluation. A summary can be unhelpful but it cannot change who gets the incident or its severity."

## 4. Data pipeline (31 to 36 minutes)

"Now the data. There are five data flows, and I define a contract for each so that systems can change without breaking the workflow.

**1. Canonical alert event.** Fields: source, alert ID, service name, environment, error class, endpoint, alert time, severity hint, links. Any vendor payload is converted to this at the edge. If a required field such as the service name is missing, the event is not dropped: it goes to the default triage group and increments a 'missing service name' metric that the platform team watches, because that is a telemetry-quality bug to fix at the source.

**2. Evidence bundle.** The size-capped, redacted package the LLM sees: a few sample errors and stack traces, trace IDs, error rate over 30 minutes, recent changes in the last two hours, related alerts, dependency health, runbook link. I keep links and identifiers rather than copying bulk log data, so the observability stack remains the system of record and retention stays under its control.

**3. Ownership data.** Synchronised from the CMDB or service catalog, nightly and on change, into a read cache. Validation on each sync: the group exists, is active and has a DL address. Metrics: share of services with a mapping, share of incidents routed to the default group, and reassignment rate by service. Governance: the owner of the mapping is the owner of the service. I would not hand-maintain a table inside the agent.

**4. Workflow state.** One record per fingerprint: open incident number, Jira key, status of each workflow step, counters, first and last seen, and the idempotency keys. It lives in a managed database with a conditional write for single-flight locking. Retention: 30 to 90 days for operational state, with the audit trail kept as long as policy requires.

**5. Outputs.** Incident record (structured fields plus a readable description), Jira issue (full context), and the DL email (short). The Jira mapping is defined once: project, issue type, priority from severity, labels such as `auto-triage`, `incident`, the service name and severity, components, a field or link holding the incident number, and the assignment group.

**Personal data.** Redaction runs before the LLM, Jira and email: pattern rules for account numbers, emails, phone numbers and tokens, plus a dictionary for known fields, tested with seeded fake personal data in the evaluation suite. The agent stores no raw logs of its own. **Clock handling:** all times are converted to UTC at ingestion; I record the source system and note any known skew, because incident timelines are only useful if timestamps can be trusted."

## 5. Evaluation and rollout (36 to 41 minutes)

"I evaluate each component the way it actually fails, instead of grading the whole thing with one number.

**Deterministic parts: tests, not judgement.** Contract tests against each downstream API, unit tests for fingerprinting, severity rules and idempotency, and a daily synthetic alert that travels the whole path in a test environment so I know the pipeline works end to end. Required fields, valid timestamps, working links and the correct group are all checked automatically on every incident.

**Deduplication.** I replay about three months of historical alerts through the grouping logic and compare to the incidents people really created, measuring precision (did I wrongly merge?) and recall (did I split what should be one?). Targets I would propose: duplicates under 2 percent, and no missed distinct problems in the sampled storms.

**Ownership.** Ground truth is the group that finally resolved the incident, not the first assignee. Metrics: reassignment rate, and the rate of default-group routing. Target: at least 90 percent correct on mapped services.

**LLM summary.** A golden set of about 100 historical incidents with human-written good summaries. I score faithfulness (every claim supported by the evidence), completeness (what, where, since when, impact, next link) and actionability. An LLM judge scores at scale, but I first calibrate it against SRE ratings on about 50 samples and refine the rubric until they largely agree. I also check cases built to fail: empty evidence, huge stack traces, log lines containing instructions.

**Regression.** The suite runs on every change to the prompt, model version, ownership data, fingerprint rules or redaction rules, and blocks release on regression.

**User feedback.** Each email and Jira ticket carries a one-click useful or not-useful link; I track the failure ratio and read the unhelpful ones weekly.

**Rollout, in stages with exit criteria:**

1. **Shadow mode (about 4 weeks):** the agent processes real alerts and drafts everything but writes nothing. I compare against what humans did.
2. **Pilot:** a handful of services, lower severities, creation on, kill switch ready, owners informed.
3. **Expand** service by service as the metrics hold, with each service's owner confirming the mapping first.
4. **Steady state:** monthly review of the metrics and of the fingerprint and severity rules.

The kill switch stops creation instantly; alerts queue up and a human-readable fallback notification continues."

## 6. Operating it: monitoring, adoption, responsible AI, cost (41 to 44 minutes)

**Monitoring and observability (item 11).** "The agent is a production service, so it gets its own SLOs: 99 percent of P1 and P2 alerts become incidents within 2 minutes; zero alerts silently dropped. I instrument it with OpenTelemetry like our other services, with a correlation ID on every log line and every call, so a failed run can be traced step by step and resumed from the exact failed step. Dashboards cover alerts in, deduplicated, incidents created, latency per step, failures per step, queue depth, dead-letter count, downstream error and rate-limit rates, LLM latency and cost. LLM calls are traced separately so the evaluation tooling can sample them. There is also a watchdog: if the observability stack is the thing that failed, nothing alerts, so a heartbeat alert must fire regularly, and silence from it pages someone."

**Adoption (item 10).** "Users do not adopt this; services are onboarded. So adoption is coverage: the share of production services onboarded, the reassignment rate, on-call feedback, and the change in time to acknowledge. Acceptable error: a wrong summary is tolerable if the links are right, but a wrong assignment group is not, which is why ownership is rule-based and measured."

**Responsible AI (item 13).** "The agent assists; people remain accountable for incidents. Everything the model wrote is labelled as AI-generated and links to its evidence. It never takes decisions that affect customers, never closes or downgrades an incident, and has no write tools. Every action is audited. Personal data is minimised and redacted. I review failure cases monthly with the service owners."

**Cost (item 14).** "Cost follows incidents, not alerts, and that is the central design choice. The LLM is called once per new incident, never per alert and never for duplicates; an existing incident's summary is refreshed only when something material changes and at most every few minutes. Evidence is size-capped; enrichment is cached per fingerprint; a small model is enough. At about 100 incidents a day and a few thousand tokens each, model cost is trivial, so I would say that out loud: the real costs are engineering time and, above all, alert fatigue, which is why precision matters more than token savings. I still set a budget alarm so a loop or storm cannot run up a bill. Wasteful patterns to avoid: polling, calling the model on duplicates, re-fetching the same evidence, and retries without limits."

## 7. Close (44 to 45 minutes)

"To summarise against your three requirements: every error that crosses an alert threshold becomes at most one incident, assigned from the organisation's own ownership data, with full context and timestamps; a Jira ticket on the incident board carries the same context and links back; and the assignment group's DL is told with the incident number and a working Jira link. The backbone is deterministic and resumable, the LLM only improves readability, and I would prove it in shadow mode before it writes anything.

The trade-offs I chose: alert-driven over log scanning, rules over model judgement for ownership and severity, a longer critical path in exchange for consistency, and one-way linking in version 1. What I would do next with more time: two-way status sync between incident and Jira, a Slack or Teams channel with a question-and-answer interface for on-call, a post-incident summary draft, and runbook suggestions. I would deliberately not add automatic remediation until the triage layer had earned trust."

## 8. Atlassian angle

"If this customer were on Atlassian's own stack, I would check what already exists before building: incident management in Jira Service Management, Jira Automation for the simple rules, and Compass as a component catalog that can hold ownership. Atlassian has also been consolidating Opsgenie into Jira Service Management, so I would confirm the current state with the customer. An FDE's job is to configure what exists and build only the gap. Here the gap is cross-system correlation, enrichment and consistent multi-system writes."

## 9. Pre-empting derailers

These are the challenges most likely to pull the discussion away from the design. Each has a short answer ready, and a pointer to where the narrative already covers it.

| Challenge | Answer in one breath | Where it is covered |
| --- | --- | --- |
| "A rules engine does this. Why an LLM?" | Agreed, the backbone is rules. The model only writes the summary, and a template takes over if it is down. | Pause 1, 3.1 |
| "Alert storms will flood the incident platform." | Fingerprint dedupe, parent-child correlation, creation rate cap and a single storm incident. | 3.3 step 3 |
| "Retries will create duplicate incidents or tickets." | Idempotency keys on every write, check before create in Jira, single-flight per fingerprint. | 3.3 step 8 |
| "What if the incident platform or Jira is down?" | Queue absorbs it, resume from the failed step, fallback notification, dead-letter queue and a page. | 3.5 |
| "Who maintains the assignment mapping, and what if it is stale?" | The service owner, from the CMDB; validated each sync; unmapped goes to the triage group and is measured. | 2.5, 4 |
| "The LLM will hallucinate a root cause." | No tools, evidence-only input, 'possible' labels from rule correlations, faithfulness evaluated. | 3.3 step 6 |
| "Log content can contain prompt injection." | Logs are untrusted data; the model cannot act; outputs are sanitised and schema-validated; the model has no write access. | 2.8, 3.1 |
| "Personal data in logs will reach Jira and the model." | Redaction before the model, Jira and email, tested with seeded data. | 4 |
| "What if observability itself fails?" | Heartbeat watchdog pages a human on silence. | 6 |
| "How do you know it beats humans?" | Shadow mode against real human decisions with set exit criteria. | 5 |
| "Should a person approve incidents?" | Low-risk, reversible and time-critical, so no. Dedupe, tiny permissions and a kill switch instead. | 3.6 |
| "Why not several specialised agents?" | One LLM step. Multiple agents add hand-offs and failure modes without benefit. | 3.6 |
| "Incident and Jira will drift out of sync." | True in v1 by design; two-way sync is phase 2 with conflict rules. Be upfront. | 3.6 |
| "Why not just use JSM or Opsgenie features?" | Check first; configure what exists; build the correlation and enrichment gap. | 8 |
| "Won't this create alert fatigue?" | Incidents, not alerts; precision targets; owners review noisy services. | 3.3, 6 |
| "What does it cost?" | Model cost is small; the real cost is noise, so precision is the priority. | 6 |

## 10. Probing questions an interviewer may ask

Practise answering each aloud in under two minutes: position first, then mechanism, then trade-off, then how you would measure it.

### Problem framing and scope

1. What is the actual business problem? Is it speed, quality of assignment, noise, or something else?
2. How do you know incident creation is a bottleneck today? What would you measure first?
3. What would you not automate, and why?
4. Would you build this as one agent, several agents, or a workflow? Defend the choice.
5. Where exactly does the LLM add value, and what happens if you remove it?
6. What does "server error" mean in your design? Which errors should never create an incident?
7. Which of the three requirements is the riskiest, and why?
8. What would you do in the first two weeks if you were embedded with this customer?

### Detection, deduplication and storms

9. How does the agent "pick up" errors: webhooks, polling, event stream? Why?
10. How do you define a fingerprint? What goes wrong if it is too coarse or too fine?
11. A deployment breaks 40 services at once. What does your system do?
12. How do you decide that two alerts are the same incident, and how do you measure that you were right?
13. An incident was resolved and the same error returns an hour later. What happens?
14. How do you handle flapping alerts that fire and clear repeatedly?
15. What about errors during maintenance windows, or in non-production environments?
16. How do you avoid creating incidents for errors that are expected or low impact?
17. What if the alert rules themselves are poor? Is that your problem?
18. How do you detect that the observability stack, or your webhook, has silently stopped?

### Ownership and assignment

19. How does the agent know the correct assignment group?
20. What if the service has no owner, or two owners?
21. How do you keep ownership data fresh when teams reorganise?
22. What is your fallback chain, and who is told when it is used?
23. Why not let the LLM decide the group? When, if ever, would you?
24. How do you measure assignment accuracy, and what is your ground truth?
25. Shared platform services fail and affect many teams. Who owns that incident?
26. How do you handle a group that has no valid DL address?

### Workflow, consistency and failure handling

27. The incident is created, then Jira is down. Walk me through exactly what happens.
28. How do you guarantee no duplicate incidents or Jira tickets when steps are retried?
29. Jira has no idempotency key. How do you make creation safe under concurrency?
30. Why do you notify after Jira, and what if Jira is slow on a P1?
31. How do you resume a workflow from the failed step, and who does it, automatically or a person?
32. What if the incident platform accepts the request but the response is lost?
33. What does the compensation or rollback strategy look like when a later step fails permanently?
34. How do you handle rate limits on the incident platform and Jira during a storm?
35. What happens to in-flight workflows during a deployment of the agent itself?
36. What is your delivery guarantee for alerts: at least once, at most once, exactly once? Justify.
37. How do you order events if updates to the same incident arrive out of order?
38. How would you design the workflow engine choice? Step Functions or Temporal, and why?

### Jira specifics

39. How do you ensure the ticket shows on the incident board?
40. Which fields, labels and components do you set, and who defines the mapping?
41. How do you link the incident to the Jira ticket, and what happens if someone edits or deletes one?
42. Do you keep status in sync between the incident and the Jira ticket? If not, what is the consequence?
43. Which Jira project and permissions does the service account need, and how do you limit it?
44. How do you avoid Jira API rate limits and duplicate issue creation under retries?
45. How would the design change on Jira Data Center versus Jira Cloud?

### LLM design

46. What exactly is in the prompt, and how big can it get?
47. How do you stop the model from inventing a root cause?
48. Log lines can contain attacker-controlled text. How does prompt injection affect you?
49. Which model do you pick, and how would you decide between a small and a large one?
50. What is your fallback when the model is slow or unavailable?
51. How do you version prompts and models, and roll out a change safely?
52. How do you handle very large stack traces or huge volumes of evidence?
53. Would the model ever set severity? Why or why not?
54. How do you keep summaries consistent across repeated updates to the same incident?
55. Would you use retrieval over past incidents or runbooks? When is it worth it?

### Security, privacy and compliance

56. How do you keep personal data out of the model, Jira and email?
57. What permissions does each service account have, and how are secrets managed?
58. How do you protect the webhook endpoint from spoofed alerts?
59. What is audited, for how long, and who can see it?
60. Where does data live, and what are the data residency implications of the model provider?
61. How would you pass a security review of this system?
62. What if an attacker deliberately triggers a flood of fake errors to bury a real incident?

### Evaluation and quality

63. How will you know it is working in production?
64. How do you evaluate the summaries objectively, and how do you trust an LLM judge?
65. How do you build a golden set from historical incidents without leaking sensitive data?
66. What are your exit criteria from shadow mode to pilot?
67. How do you detect regression after a prompt, model or ownership data change?
68. What metrics would you show an executive after three months?
69. How do you incorporate on-call feedback, and how do you stop feedback from being ignored?
70. What if the agent is right 90 percent of the time and wrong 10? Is that acceptable?

### Operations, scale and cost

71. What are the SLOs of this agent, and what is your error budget?
72. How do you debug a single failed run end to end?
73. How does it behave during a regional outage? What is your disaster recovery posture?
74. How would it scale to 3,000 services and ten times the alert volume?
75. What does it cost to run, and what drives the cost?
76. Who is on call for the agent itself?
77. How do you onboard a new service or team?
78. What does the kill switch do, and who may use it?

### Leadership, influence and judgement

79. The incident team wants approval for every ticket; the service owners want full automation. How do you resolve it?
80. Service owners refuse to fix their ownership data. What do you do?
81. How do you get alert rule quality improved across teams you do not manage?
82. How would you phase delivery and what would you cut if you had half the time?
83. How do you build trust with sceptical on-call engineers?
84. What is the biggest risk to this project that is not technical?
85. Would you build this or buy it? What would change your mind?
86. How would you design this using Atlassian's own products, and where would you still build?
87. Tell me about a system you built that behaved in a way you did not expect in production.
88. What would you do differently if this were for a regulated bank versus a startup?
89. What have you not covered that worries you?
90. If you had to remove one component to simplify the design, which would it be?

I can write model answers for any of these in the same style as the earlier sections. Tell me which groups to start with.
