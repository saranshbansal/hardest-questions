# Principal FDE Walkthrough: Enterprise Project and Team Intelligence Assistant

Scenario: a new customer wants one natural-language assistant that explains the state of their projects and teams, with information scattered across many enterprise tools. It must answer questions about recent developments and changes, risks to upcoming releases, and blocked work with its dependencies and reasons.

## How to use this walkthrough

- It is a first-person script following your plan: requirements, high-level design, data pipeline, evaluation, operations.
- Volumes and targets are **assumptions I state aloud** and invite the interviewer to correct. They are starting values, not facts.
- **\[PAUSE\]** marks a deliberate stop to invite questions, with prepared answers for the likely ones.
- Speaking plan is 38 minutes. The other 7 are reserved for questions, so if you are interrupted, drop depth, not structure.
- This scenario is mostly about five things an interviewer will test: **how you retrieve from many sources, how you resolve what "Project X" means, permissions, how you keep answers reliable when the model reasons over retrieved text, and what "agentic" really buys you here.** Because the customer is new, discovery and onboarding also matter.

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

"Let me restate the problem. The customer's information about their work is spread across several tools: a work tracker, documents and wiki pages, chat, code and build systems, perhaps an incident tool. To find out how a project is going, someone has to open all of them and piece it together by hand, which is why status meetings and weekly reports exist. They want one assistant that can answer three kinds of question in plain language: what has changed recently in an area, what might put an upcoming release at risk, and what work is blocked, by what, and why.

Here is how I see it. These three questions are different kinds of problem, and treating them as one 'chat with your documents' feature is the main mistake to avoid.

- **Blocked work and dependencies** is mostly a **structured** problem. The links between tickets already exist in the tracker. The hard part is following them across projects and finding the reasons in comments and threads.
- **Recent changes** is a **time-window** problem: collect what happened in an area since a date, rank it by significance, and group it so that it can be read in a minute.
- **Release risks** is a **judgement** problem. No system contains 'the risks'. I can gather indicators, such as scope still open against time left, new blockers, failing builds and worried comments, and present them with evidence. I should not claim to predict.

My position: use language models for reading and explaining, and use code for finding, counting and following links. Retrieve with the asker's own permissions. Give every statement a source and a timestamp. And be honest when evidence is missing or sources disagree. I would call this a bounded agentic system: one orchestrator with a small set of read-only tools and a playbook for each question type, not an open-ended agent.

Success measures I would propose, which you can adjust:

- On a golden set of real questions, at least 90 percent of answers are rated correct and useful by the people who own the topic.
- At least 95 percent of statements are supported by the cited source.
- For blocked-work questions, at least 95 percent recall of blockers, checked against the tracker's own links.
- Zero permission leaks.
- First words of an answer in under 3 seconds and a complete answer in under 20 seconds at p95.
- Weekly active use, and a measurable reduction in time spent preparing status reports."

## 2. Requirements and clarification (4 to 14 minutes)

"Because this is a new customer, I will treat this as discovery. I will go through nine areas. For each: what I would ask, what I am assuming, and what it means for the design. Please correct my assumptions."

### 2.1 Personas

- **I assume:** the **executive or stakeholder** wants a short answer with the top points, confidence and a way to see the evidence. The **product or project manager** wants detail: lists, owners, dates and links. The **team lead or engineer** wants technical blockers, who is waiting on whom, and what to do next.
- **Design implication:** the same evidence, three presentations. The facts and sources are identical; length, structure and vocabulary differ. The persona comes from the user's role and an explicit toggle, not from guessing.

### 2.2 Cadence

- **I assume:** mostly on demand, asked ad hoc in chat. Later, scheduled digests such as a weekly release-risk summary for a product area. Freshness expectations are minutes for work status and hours for documents.
- **Implication:** version 1 is question and answer. Proactive digests reuse the same playbooks and are phase 2.

### 2.3 Integration points

- **I would ask:** which tools hold the truth for each kind of information, and which have APIs?
- **I assume:** a work tracker (for example Jira) with projects, epics, issues, links and release versions; a wiki or document store (for example Confluence or SharePoint) with plans and decisions; code and build systems (pull requests, deployments, pipeline status); chat (Slack or Teams) for discussion; maybe an incident tool and a roadmap tool; the corporate directory for people, teams and managers.
- **Implication:** every source gets a connector behind one interface, with read-only scopes. I start with two or three sources that answer most questions, probably tracker, wiki and code and build, and add chat and others once the first loop works.

### 2.4 Channels

- **I assume:** an in-product web chat first, then Slack or Teams. Answers stream in, with a sources panel.
- **Implication:** the answer format must degrade well, from a rich panel to plain chat text, and the identity of the asker must flow through every channel.

### 2.5 Data and modelling

- **I would ask:** what does the customer mean by 'project', 'product area' and 'release', and how do those map to tool objects?
- **I assume:** there is no clean mapping. One project may be a Jira project, three epics, a wiki space, two repositories and a chat channel. So I need a lightweight **entity catalog** that links names to objects across tools. I build it from links that already exist: issue keys in pull requests and wiki pages, wiki pages that link to epics, naming conventions, release versions, and the directory. People confirm and correct it, and I do not ask anyone to build a mapping from scratch.
- **Implication:** entity resolution is a first-class component, because a perfect model answering about the wrong project is worse than no answer.

### 2.6 Models

- **I assume:** a mid-size model in region for planning and synthesis, a smaller model for classification and extraction tasks, structured outputs, and no fine-tuning at the start.
- **The rule I will defend:** **code counts, the model explains.** Percentages complete, ages, counts, dependency chains and date arithmetic are computed by code and handed to the model as facts. The model reads comments and threads to extract reasons, writes the narrative, and cites sources. That removes the most common source of wrong numbers.

### 2.7 Performance and scale

- **I assume:** about 3,000 users, 500 teams, about 10,000 questions a day and up to 100 at once; millions of tracker items and comments, a couple of hundred thousand wiki pages, and chat limited to selected public channels. Targets: first tokens under 3 seconds, full answer under 20 seconds at p95, source changes visible within about 5 minutes for work status.
- **Implication:** freshness-critical structured data is queried live with the user's identity; unstructured text is indexed. Parallel retrieval and streaming are required to meet the latency target.

### 2.8 Compliance, security, governance

- **I assume:** a large enterprise with confidential projects, restricted spaces, private chat channels, GDPR obligations and data residency rules.
- **Implication:** **permissions come first.** Retrieval runs as the asking user, so a person never receives a summary built from something they cannot open. Shared caches and precomputed summaries are keyed by access, or avoided. Chat is limited to public channels by default. Every query is audited. All model calls stay in region with no training on customer data. Indexed text is untrusted: a wiki page or chat message can contain instructions aimed at the model.

### 2.9 What the assistant may and may not do

- **The assistant may:** read from connected sources as the user, compute, summarise, explain and cite.
- **The assistant may not:** change anything in any tool, send messages, or state a prediction as a fact. In version 1 it is read-only, so the worst outcome of a model mistake is a wrong answer, not a wrong action.

### &#91;PAUSE 1\] (14 to 16 minutes)

"That is the requirements picture. Before I go into the design, are there assumptions you would change, or an area you want to go deeper on?"

**Prepared answers for likely interruptions**

*Why not just use enterprise search or an off-the-shelf assistant?* "I would evaluate those first, and if the customer is on Atlassian, check what Rovo already covers. Search and chat features are good at finding and summarising documents. The gap I expect is reasoning across structured state: following blocker chains across projects, computing release status, and keeping definitions consistent, all with evidence and permissions. I would build only that gap."

*Why an agentic system rather than plain retrieval augmented generation?* "Because these questions are not answered by the top five similar passages. 'What is blocked and why' needs a traversal of links. 'What changed' needs a query over a time window. Retrieval of text is one tool among several. But I keep the agent bounded: a playbook per question type, a small tool set, and a step budget."

*How do you stop it hallucinating a status?* "Facts and numbers come from code and tool results, not the model's memory. The model must cite a source for each statement. Anything unsupported is removed, and when evidence is missing the answer says so."

## 3. High-level system design (16 to 28 minutes)

### 3.1 Principles

"Five principles drive everything.

1. **Retrieve as the user.** Permissions are enforced at the source or at the index, never by the model.
2. **Code counts, the model explains.** Computation is deterministic; interpretation is the model's job.
3. **Every statement has a source and a timestamp.** No citation, no statement.
4. **Say what you do not know.** Missing sources, stale data and conflicts are shown in the answer.
5. **Bounded autonomy.** Read-only tools, a playbook per intent, and hard limits on steps and time."

### 3.2 Architecture

```
User question (chat, authenticated; identity token travels with every call)
        |
        v
[Query understanding]
   intent: changes | release risk | blockers | other
   entities: area / project / release / team / time range
   resolve against [Entity catalog]; ask one clarifying question if ambiguous
        |
        v
[Orchestrator: playbook per intent, step and time budget]
        |
        +--> Structured tools (live, as the user): tracker search, issue links and
        |      dependency traversal, release status, recent changes, PRs, deployments,
        |      build health, incidents
        +--> Text retrieval (index with access filter): wiki, documents, chat excerpts,
        |      comments, release notes: keyword plus vector, rerank
        |
        v
[Evidence pack, built by code]
   metrics and chains computed; items with sources, timestamps, freshness; conflicts and gaps listed
        |
        v
[LLM synthesis, persona format, no tools] --> answer with citations
        |
        v
[Verification: citations exist and support claims, numbers match the pack]
        |
        v
Answer streamed + sources panel + follow-up suggestions + feedback

Every step: trace, audit log, metrics, evaluation sampling
```

### 3.3 The flow, step by step

**Step 1: Understand the question.** "A small model classifies the intent: recent changes, release risk, blocked work, or other. It extracts entities and a time range: the product area, project, team, release, 'this week'. It resolves them against the entity catalog. If a term is ambiguous, for example two projects both called 'Phoenix', I ask **one** clarifying question with options, and I state any default I apply, such as 'I looked at the last 7 days'. For questions outside the three intents, the assistant falls back to ordinary retrieval and answers more cautiously."

**Step 2: Plan with a playbook.** "Each intent has a playbook: a defined list of retrievals and computations. The orchestrator runs it, with room to take a few extra steps if evidence is thin, within a budget, for example 12 tool calls and 30 seconds. Independent calls run in parallel."

**Step 3: Retrieve evidence.** "Structured tools call the source APIs **as the user** through delegated access, so the source enforces permissions. Text retrieval queries an index of documents and comments. Each indexed chunk carries its allowed users and groups, and the query is filtered by the asking user's current groups. For sensitive spaces I also re-check the top results with the source. Chat is indexed from public channels, and only as short excerpts with links."

**Step 4: Build the evidence pack in code.** "Code assembles facts: the list of blocked items with their blocking chain, counts and ages, scope done against scope remaining for a release, items changed since a date, grouped by epic or component. Each item keeps its source, a link, a timestamp, and its freshness. Code also lists **gaps** (a source that failed or was not connected) and **conflicts** (the tracker says 'In progress', a chat thread says 'blocked')."

**Step 5: Synthesise.** "The model receives the evidence pack, not the raw world. It writes the answer in the persona's format and must cite an item for every statement. For 'why is this blocked', it extracts the reason from comments and linked threads, with a quote. For risks, it groups the indicators and explains each one. It reports conflicts and gaps in the answer."

**Step 6: Verify.** "Code checks that every citation refers to an item in the pack, that numbers in the text match the pack, and that no statement is uncited. A second, cheaper pass checks higher-risk claims, such as a stated cause, against the cited text. Failing statements are removed or the answer is regenerated once."

**Step 7: Deliver and learn.** "The answer streams, with a sources panel showing the item, its link and its freshness, a confidence note, and suggested follow-ups ('show the chain', 'who owns the blocker'). Thumbs up or down with a reason are logged. Everything is traced."

### 3.4 The three question types in detail

**Recent developments and changes.** "Inputs: scope and time window. I query the tracker's change history (items created, resolved, status changes, scope changes), merged pull requests and deployments, wiki edits and new decisions, release notes, and incidents. I rank by significance using rules: priority, customer visibility, link to a release or goal, number of people affected. I cluster by epic or component and summarise each cluster in one or two lines. The aim is the ten most important developments, not a changelog."

**Risks to an upcoming release.** "I resolve the release (a version, milestone or date). Indicators computed in code: scope completed against time remaining, scope added after the freeze, open blockers and critical defects, trend in build and test health, unfinished dependencies on other teams, long-stalled in-progress items, and planned absence if the data exists. The model adds concerns raised in comments and threads, with quotes. Each risk shows its evidence, a rule-based severity indicator, and a confidence note. I describe these as **indicators, not predictions**, and I do not say a release will slip."

**Blocked work and dependencies.** "I find items that are flagged, in a blocked status, or linked as 'blocked by', and traverse dependencies across projects to a limited depth. I also find soft blockers: waiting on review or approval beyond a threshold. For each, I show what it is waiting on, the owner, how long, and what depends on it downstream. The **reason** comes from the latest comments and linked threads, quoted. The answer highlights root blockers, those holding up the most work, because that is what a manager acts on."

### 3.5 Failure handling

"If a connector is slow or down, the answer is built from the remaining sources and says clearly which source is missing and what that means for confidence. If the model is unavailable, the assistant returns the structured results (the blocked list, the changes list) with links and no narrative, which is still useful. Rate limits are respected with caching, backoff and prioritisation. If a tool returns a permission error, I treat it as 'cannot see', never as 'does not exist', and say so. If the question cannot be resolved to a known entity, I ask, and I do not guess."

### 3.6 Key decisions and trade-offs

- **Bounded playbooks over a free-roaming agent.** Less flexible for odd questions, but predictable, testable and faster. The free-form path exists with a lower confidence label.
- **Live queries for work status, an index for text.** Live is fresher and respects permissions but costs latency and rate limits; the index is fast but can be stale. I use each where it fits.
- **Querying as the user instead of a service account.** More complex authentication and rate-limit handling, but the only way to be sure no one sees more than they should.
- **Code computes, the model explains.** More engineering up front, far fewer wrong numbers.
- **Entity catalog built from existing links, with human correction.** Imperfect at the start, but it improves with use and avoids a manual mapping project.
- **Read-only in version 1.** Smaller value than an assistant that acts, and far smaller risk.

### &#91;PAUSE 2\] (28 to 31 minutes)

"That is the core design. Where would you like to go deeper: retrieval and permissions, entity resolution, how I keep answers reliable, or the three question types?"

**Prepared answers**

*How do you resolve what 'Project Phoenix' means?* "From the entity catalog. It links names and aliases to tracker projects and epics, wiki spaces, repositories, channels and releases, built from links that already exist: issue keys in pull requests, wiki pages that reference epics, release versions, naming conventions. If a name matches more than one entity, I ask one question with the options and remember the answer for that user. If nothing matches, I say so instead of searching loosely."

*What if the tracker and the chat disagree?* "I show both. The answer says 'The tracker shows this In Progress; a chat message from Tuesday says it is waiting on legal', with both links and timestamps. I do not silently choose, because the disagreement is itself useful information."

*How do you make sure the answer is not stale?* "Work-status data is queried live. Indexed text is updated by events within minutes. Every cited item shows its freshness, and the answer states the time it was assembled and any source that is delayed."

## 4. Data pipeline (31 to 36 minutes)

"There are seven data flows. Each has a contract so that sources can change without breaking the assistant.

**1. Connectors and ingestion.** One connector per source, read-only. Each does a backfill once, then stays current through webhooks or change feeds, plus a periodic reconciliation to catch missed events and deletions. Each respects the source's rate limits and has a freshness target: minutes for work status, hours for documents. I monitor lag per source.

**2. A normalised item schema.** Every object, whatever its source, becomes one shape: ID, source, type (issue, page, message, pull request, build), title, text or excerpt, author, created and updated times, status, typed links to other items (parent, blocked by, mentions, implements), tags for project, area and release, access list, and URL. Everything downstream works on this shape.

**3. The search index.** For text only. Chunking follows structure: an issue is its description plus its comments; a wiki page is split by heading; a chat thread is a window of messages. Each chunk keeps its metadata and **access list**, and is searchable by keyword and by vector. The embedding model is versioned, because changing it means re-embedding the corpus.

**4. The entity catalog and work graph.** Nodes: projects, epics, releases, repositories, spaces, channels, teams, people. Edges: typed links with a confidence and a source, built from existing relationships: issue keys in pull requests and wiki pages, wiki pages that link to epics, release versions, naming patterns, directory data. Each edge records its evidence. Users can correct it and the correction is kept. It is refreshed nightly and on change events.

**5. The live query layer.** Wrappers around source APIs for status, links and recent changes, called with the user's identity. Results are cached briefly, keyed by the asker's access scope so one person's cache is never served to another. It has a rate-limit budget per source.

**6. Evidence packs and audit.** For every answer I keep the pack: item IDs, hashes, timestamps and the excerpts used, not full copies of documents. That supports audit, debugging and evaluation, with a retention limit.

**7. Feedback and evaluation data.** Thumbs, reasons, corrections to entity resolution, and which sources users opened.

**Customer-specific definitions.** Discovery captures a small configuration: what 'blocked' means here (status names, flags, link types), how a release is represented, how areas map to projects, and what counts as significant. I keep these as configuration, not code, so onboarding the next customer is days, not months.

**Data quality problems I expect.** Teams that do not link dependencies, statuses used inconsistently, releases not tracked as versions, stale tickets, duplicate pages, and renamed projects. I handle them by surfacing coverage in the answer ('this team rarely records dependencies, so blockers may be undercounted') and by reporting data-quality findings back to the customer.

**Privacy handling.** Chat is limited to public channels, excerpt-sized and linked. Deletions and permission changes in the source propagate to the index. A person's data can be removed on request. Retention is set per source."

## 5. Evaluation and rollout (36 to 41 minutes)

"I evaluate by question type, because they fail in different ways.

**A golden set.** About 100 to 150 real questions, collected from the people who prepare status reports today, across the three intents and the three personas, plus variations. Each has a reference: the expected key facts and the sources they should come from, written or confirmed by someone who owns the topic.

**Blocked work.** This has partly objective ground truth in the tracker's links, so I measure **recall and precision of blockers automatically**, check the dependency chain for correctness, and have experts grade the quality of the stated reasons against the comments.

**Recent changes.** Did the answer include the changes an expert would call most important? Did it include anything that did not happen? Was the time window right? I compare with the real change history.

**Release risks.** These are judgements, so I use expert review of each flagged risk (real concern, or noise?) and a **retrospective back-test**: for the last six releases, run the assistant two weeks before the release date and see whether the problems that actually occurred were flagged, and how many flags were false alarms.

**Cross-cutting checks.**

- *Faithfulness and citation support:* every statement supported by its cited source, scored by a judge model that I first calibrate against expert ratings, and a human sample.
- *Numbers:* checked deterministically against the evidence pack.
- *Abstention:* questions with no answer in the data, where the right behaviour is to say so.
- *Conflicts and gaps:* planted disagreements between sources and a disabled connector, to confirm they are reported.
- *Entity resolution:* labelled phrases, including ambiguous ones.
- *Permissions:* test users with different access, including a restricted space and a recently revoked permission. A single leak fails the release.
- *Injection:* instructions planted in a wiki page, a comment and a chat message, to confirm they change nothing.
- *Latency and cost,* per intent.

**Regression.** The suite runs on every change to prompts, model version, retrieval settings, connectors and playbooks, and blocks release if it regresses.

**Rollout in stages, with exit criteria:**

1. **Discovery and connectors** with the customer, and the definitions configured and agreed.
2. **Offline evaluation and expert review** against the golden set.
3. **Pilot** with two or three teams and an executive sponsor, labelled beta, with feedback on every answer. Exit criteria are the success measures above.
4. **Expand team by team,** adding chat only after the permission tests pass.
5. **Then scheduled digests,** reusing the same playbooks.

A kill switch exists per source and for the whole assistant."

## 6. Operating it: monitoring, adoption, responsible AI, cost (41 to 44 minutes)

**Monitoring and observability (item 11).** "The assistant is a production service with SLOs: availability, first-token and full-answer latency per intent, and freshness lag per source. I trace every question end to end: the resolved entities, the plan, each tool call with duration and result size, the retrieved item IDs, the evidence pack, and the answer, with a correlation ID. Dashboards show connector error rates, rate-limit hits, tool calls per question, abstention rate, citation-failure rate, permission-denied rates, cost per question and feedback. Quality alerts matter most: a fall in thumbs up or a rise in 'wrong project' corrections is how silent regression shows up. LLM calls are traced into an evaluation tool for sampling and review."

**Adoption (item 10).** "Success is whether people use the answers instead of building their own reports. I track weekly active users, repeat use, how often users open the sources (a sign of trust, not distrust), time spent preparing status reports before and after, and thumbs. Executive sponsorship and a few champions in each team matter. Acceptable error is stated by intent: a confident wrong answer is worse than 'I could not find that', so I bias towards abstaining, and I state a target for each intent with the customer."

**Responsible AI (item 13).** "Answers are evidence-backed, dated and carry a confidence note. Risk statements are presented as indicators for people to judge, not as predictions or verdicts. I do not build views of individual productivity, and blocked work is presented as the state of the work with owners shown neutrally, not as blame. I surface data-coverage caveats so teams that document less diligently are not unfairly shown as healthier or sicker. Permissions and chat privacy are enforced before generation. People can see why an answer was given and correct the entity mapping."

**Cost (item 14).** "A question typically uses 10,000 to 30,000 tokens across planning, evidence and synthesis. I control it by using a small model for classification and extraction, one larger model call for synthesis, playbooks that avoid exploratory loops, a source and step budget per question, reusing the evidence pack for follow-up questions in the same conversation, and skipping the model for pure lookups where a table is enough. Wasteful patterns to avoid: loading whole documents into context, re-retrieving the same evidence for each follow-up, using the largest model for classification, and unbounded agent loops. I set budget alarms per customer."

### SLA and SLOs

**Definitions, in the words I would use in the room.**

- **SLI (service level indicator):** a measurement. Example: the time from a question being sent to the first words of the answer.
- **SLO (service level objective):** our internal target for an SLI over a period. Example: 95 percent of first words arrive within 3 seconds, measured over 30 days.
- **SLA (service level agreement):** a commitment to the customer, written in the contract, with a stated consequence if missed, such as service credits or a review. It is set looser than the SLO so we have room to fix problems before we break a promise.
- **Error budget:** the allowed failure, which is 100 percent minus the SLO. A 99.5 percent availability SLO allows about 3.6 hours of failure in a 30-day month. When the budget is used up, we stop shipping risky changes and spend the time on reliability.

**My position.** "I would commit to an SLA only on what we control and can measure: availability, answer time, how quickly we handle serious problems, and permission safety. **Answer quality is a set of internal SLOs, not an SLA**, because it also depends on the customer's data: if a team never records dependencies, no assistant can find all its blockers. I will still publish the quality targets and report against them, and I would say why they are not contractual."

**Service levels** (all values are proposals to agree with the customer; each is measured per question type, and over a rolling 30 days):

| Area | SLI (what we measure) | SLO (internal target) | SLA (customer commitment) |
| --- | --- | --- | --- |
| Availability | Share of valid questions that receive an answer (including a reduced, structured one) rather than an error, measured at the gateway | 99.5% | 99.0%, excluding agreed maintenance windows |
| Speed: first words | Time from question to first streamed text | p95 within 3 seconds | None; reported only |
| Speed: full answer | Time from question to complete answer, per question type | p95 within 20 seconds, p99 within 40 seconds | p95 within 30 seconds |
| Freshness of indexed text | Delay between a change in a source and it being searchable | p95 within 5 minutes for work items and comments, within 60 minutes for documents | Documents and work items within 60 minutes |
| Freshness of status | Work status is queried live; the SLI is the age shown on each citation | Always shown; no older than the live query | None; shown in every answer |
| Scheduled summaries | Share delivered within 10 minutes of the scheduled time | 99% | 98% |
| Degraded answers | Share of answers missing a source because a connector failed | At most 2% | None; stated in the answer |
| Permission safety | Answers that show something the asker cannot access | **Zero** | **Zero**, with the customer told within 24 hours of confirmation |
| Deletion and access changes | Time for a deletion or permission change in a source to reach the index | p95 within 15 minutes | Within 24 hours; erasure requests within the agreed legal period |
| Support response | Time to acknowledge: Severity 1 (assistant down, or a permission leak), Severity 2 (a source or intent badly degraded), Severity 3 (minor) | 30 minutes, 4 business hours, next business day | The same, as agreed in the contract |

**Quality SLOs (internal, reported, not contractual).** Measured on the golden set before each release and on a weekly sample of real answers reviewed by experts and a calibrated judge model:

- At least 90 percent of answers rated correct and useful.
- At least 95 percent of statements supported by their cited source.
- At least 95 percent blocker recall against the tracker's own links.
- 100 percent agreement of numbers with the evidence pack (checked by code).
- At least 90 percent correct abstention on questions with no answer in the data.
- Cost per question within the agreed budget, with an alert at 80 percent of it.

**How I measure and enforce.**

- Availability and speed come from the gateway, using real traffic plus a synthetic question every minute for each question type, so a quiet night does not hide an outage.
- The availability SLO counts an answer built from the remaining sources, with the gap stated, as a success, because the assistant did its job; the degraded-answer rate is tracked as its own SLO so connector failures stay visible.
- Source outages are not our availability failures, but they are reported to the customer, because they affect what we can answer.
- Alerts follow error-budget burn: a page when a fast burn would use a day's budget in an hour, a ticket for a slow burn, and a review when half the monthly budget is used.
- When the budget is exhausted, we freeze non-essential changes. When a quality SLO is missed, we roll back the last prompt, model or retrieval change and pause the rollout to new teams.
- A permission leak is always Severity 1: the affected feature is switched off, the customer is informed, and a written review follows.

SLA breaches are reported to the customer monthly with the numbers, the causes and the fixes, and the SLOs and error budget are reviewed with the customer each quarter.

## 7. Close (44 to 45 minutes)

"To summarise against the three question types: for recent changes, the assistant queries a time window across sources, ranks by significance and summarises themes; for release risk, it computes indicators in code and adds concerns found in text, all presented with evidence and confidence; and for blocked work, it follows links across projects, finds root blockers and quotes the reasons. It does this with the user's own permissions, cites every statement, shows freshness, and says what it could not see.

The trade-offs I chose: bounded playbooks over a free-roaming agent, live queries for status and an index for text, code for arithmetic and the model for explanation, a catalog built from existing links over a manual mapping, and read-only in version 1. Next: scheduled digests, more sources, actions with confirmation such as nudging a blocker owner, and learning from corrections. I would not add individual productivity views."

## 8. Atlassian angle

"If the customer is on Atlassian, I would start with what exists: Jira and Confluence as sources, Rovo for search, chat and agents, the Teamwork Graph for relationships between work items, pages and people, and connectors for third-party tools. I would confirm current capabilities and limits with the customer. My job as an FDE is to configure the product to cover as much as it can, and build only the gap: the customer's definitions of blocked, release and area, structured reasoning over dependencies and release state, a rigorous evaluation set, and any sources the product cannot yet reach."

## 9. Pre-empting derailers

These are the challenges most likely to pull the discussion off the design. Each has a short answer and a pointer to where the narrative already covers it.

| Challenge | Answer in one breath | Where it is covered |
| --- | --- | --- |
| "Why not just use enterprise search or an existing assistant?" | Evaluate them first. Build the gap: cross-source structured reasoning, definitions, evidence and evaluation. | Pause 1, 8 |
| "Why agentic and not plain retrieval?" | These questions need link traversal and time-window queries, not top-k passages. Bounded playbooks keep it predictable. | Pause 1 |
| "The model will hallucinate a status." | Facts are computed by code, every statement is cited and verified, and gaps are stated. | 2.6, 3.3 step 6 |
| "What about permissions and data leaks?" | Retrieve as the user, access lists in the index, scoped caches, leakage tests. | 2.8, 3.3 step 3 |
| "Data will be stale." | Live queries for status, event-driven indexing, freshness shown in each citation. | Pause 2 |
| "What is 'blocked'? What is a 'project'?" | Customer definitions in configuration, and an entity catalog built from existing links with human correction. | 4, Pause 2 |
| "Risk is subjective. You will produce false alarms." | Indicators with evidence and confidence, not predictions, back-tested on past releases. | 3.4, 5 |
| "Sources disagree." | Show both with timestamps. The disagreement is information. | Pause 2 |
| "Chat is sensitive." | Public channels only by default, excerpt-sized, added after leakage tests. | 2.8, 5 |
| "Prompt injection through wiki or chat content." | Read-only tools, indexed text treated as data, outputs sanitised, injection tests. | 2.8, 5 |
| "Multi-step agents are slow." | Playbooks, parallel calls, streaming, small models for routing, evidence-pack reuse. | 3.3, 6 |
| "Which model?" | Chosen by testing on the golden set; small for classification, one larger call for synthesis. | 2.6, 6 |
| "How do you evaluate risk answers with no ground truth?" | Expert review plus a retrospective back-test on past releases. | 5 |
| "Will executives trust it?" | Citations, freshness, confidence, an evidence panel, and a sponsor-led pilot. | 6 |
| "Each customer's tools are different." | Connector interface, definitions as configuration, onboarding playbook. | 4 |
| "Could this become employee monitoring?" | No individual analytics, neutral framing, aggregate views, a stated policy. | 6 |
| "What does it cost?" | Modest per question with routing and reuse. The risk is unbounded loops, so budgets apply. | 6 |

## 10. Probing questions an interviewer may ask

Practise answering each aloud in under two minutes: position first, then mechanism, then trade-off, then how you would measure it.

### Framing and scope

1. What is the real problem here: finding information, understanding status, or reducing status-meeting time? How would you know?
2. Why is this three different problems and not one?
3. What would you not build in version 1, and why?
4. Why an agentic system rather than a plain retrieval-augmented chatbot?
5. Why bounded playbooks rather than a fully autonomous agent?
6. Where does the model stop and deterministic code start?
7. Why not use an existing enterprise assistant or Atlassian's Rovo? What is the gap?
8. What would you do in your first two weeks with a new customer?
9. What does success look like after three months, and what would you show an executive?

### Requirements and discovery

10. Which questions would you ask the customer before designing anything?
11. How do you find out what "blocked", "project" and "release" mean for this customer?
12. How do you decide which sources to connect first?
13. How do you handle a customer whose data is messy: no links between dependencies, inconsistent statuses?
14. How do you tailor answers to an executive, a manager and an engineer?
15. What if two teams in the same company define a release differently?
16. How would you gather a realistic set of questions to design and test against?

### Retrieval and data

17. How do you retrieve across a tracker, a wiki, chat and a code system?
18. When do you query a source live and when do you use an index?
19. How do you chunk different content types, and why?
20. How do you combine keyword and vector search, and when do you rerank?
21. How do you keep the index fresh, and how do you handle deletions?
22. How do you handle rate limits on source APIs under heavy use?
23. What is in your normalised item schema, and why?
24. How would you handle documents in several languages?
25. How do you treat chat: what do you index, and what do you exclude?
26. How do you handle very large documents and long comment threads?

### Entity resolution and the work graph

27. How do you work out what "Project Phoenix" refers to?
28. How do you build the entity catalog without a manual mapping exercise?
29. How do you keep the catalog correct as projects are renamed or merged?
30. What do you do when two entities match?
31. How would you use a graph to answer dependency questions?
32. How deep do you follow dependency chains, and how do you stop cycles?
33. How do you find the root blocker, not just the blocked items?
34. Would you use Atlassian's Teamwork Graph or build your own? When?

### The three question types

35. How do you decide what counts as a significant recent change?
36. How do you summarise a week of activity without producing a changelog?
37. How do you define a risk to a release? What evidence counts?
38. How do you avoid false alarms in risk answers?
39. How do you avoid sounding like you are predicting a slip?
40. How do you extract the reason behind a blocker from comments and chat?
41. How do you detect soft blockers, such as waiting on review or approval?
42. How would you handle a question that spans several products and teams?
43. What if a question is vague, such as "how are things going?"

### Agent design and reasoning

44. What tools does the agent have, and how are they designed?
45. How do you set the step and time budgets, and what happens on breach?
46. How do you let the agent recover when a tool returns nothing useful?
47. How do you stop the model doing arithmetic and date logic itself?
48. How do you handle conflicting information between sources?
49. How do you build and use the evidence pack?
50. How does the assistant handle follow-up questions in a conversation?
51. When would you use more than one agent?
52. How do you make the assistant say "I don't know"?

### Reliability and the LLM

53. How do you prevent hallucinated statuses and invented causes?
54. How do you verify that a citation really supports a statement?
55. What is in the prompt, and how big does it get?
56. Which model would you use for which step, and how would you decide?
57. How do you version prompts and models and roll out a change?
58. What is your fallback when the model or a connector is down?
59. How do you handle prompt injection through wiki pages or chat messages?
60. How do you keep the tone and format right for different personas?

### Permissions, security and compliance

61. How do you make sure a user never sees something they cannot open?
62. Why query as the user rather than with a service account, and what does it cost you?
63. How do you handle caching and precomputed summaries without leaking?
64. A permission is revoked a minute ago. What does the assistant do?
65. What is your approach to private chat channels?
66. What is audited and kept, and for how long?
67. Where is data processed, and what are the residency implications of the model provider?
68. How would you handle a request to delete a person's data?
69. How would you pass a customer's security review?

### Evaluation and quality

70. How do you build a golden set, and who writes the reference answers?
71. How do you measure blocker recall and precision?
72. How do you evaluate risk answers with no ground truth?
73. How would you run a retrospective back-test?
74. How do you trust a judge model, and how do you calibrate it?
75. How do you test for permission leaks?
76. How do you detect silent regression in production?
77. What are the exit criteria from pilot to wider rollout?
78. How do you show that the assistant actually saved time?

### Operations, scale and cost

79. What are your SLOs, and how do you hit the latency target with several tool calls?
80. How do you debug why a particular answer was wrong?
81. What happens at 100 concurrent questions during a Monday morning peak?
82. What does it cost per question, and what drives it?
83. How do you onboard a second customer or a new data source quickly?
84. Who supports it, and what does an on-call incident look like?
85. What does the kill switch do?

### Leadership, influence and judgement

86. An executive wants a number for "probability of delay". What do you say?
87. Teams worry the assistant will be used to judge them. How do you respond?
88. How do you convince a sceptical customer to trust the answers?
89. Would you build or buy this? What would change your mind?
90. What have you not covered that worries you?

I can write model answers for any of these in the same style as the earlier sections. Tell me which groups to start with.
