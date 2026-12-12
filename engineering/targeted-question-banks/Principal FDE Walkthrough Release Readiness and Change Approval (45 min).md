# Principal FDE Walkthrough: Release Readiness and Change Approval Agent

Scenario: before a release goes to production, an agent gathers evidence from CI/CD, test results and open defects; scores the risk and recommends go or no-go; then requests the right approvals and records the decision.

## How to use this walkthrough

- It is a first-person script following your plan: requirements, high-level design, data pipeline, evaluation, operations.
- Volumes and targets are **assumptions I state aloud** and invite the interviewer to correct. They are starting values, not facts.
- **\[PAUSE\]** marks a deliberate stop to invite questions, with prepared answers for the likely ones.
- Speaking plan is 38 minutes. The other 7 are reserved for questions, so if you are interrupted, drop depth, not structure.
- This scenario is mostly about three things an interviewer will test: **deterministic scoring versus model judgement, the audit trail, and who is accountable for the decision.** Come back to them often.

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

"Let me restate the problem. Before a release goes to production, someone has to decide whether it is safe. Today that usually means a release manager chasing evidence across the pipeline, the test tools and the defect tracker, and a change board reviewing a pack someone assembled by hand. I need an agent that does three things: gather the evidence from CI/CD, tests and open defects; score the risk and recommend go or no-go; and request the right approvals and record the decision.

My position, before any design, is this: **the decision belongs to people. The agent's job is to make the evidence complete, make the risk assessment consistent and explainable, and make the record trustworthy.** Three commitments follow.

First, the score and the go or no-go gates are deterministic, versioned policy that the change board owns. They are not model judgement. A model that decides whether a bank ships software, and cannot be replayed or explained to an auditor, is a liability. The LLM writes briefs and points out things worth a human's attention, and that is all.

Second, missing evidence is treated as risk, never as a pass. If a test result cannot be found, that is not 'no failures'.

Third, an approval is bound to the exact build artifact it was given for, and the decision is recorded immutably with the evidence it was based on.

Success measures I would propose, which you can adjust:

- 100 percent of production changes have a complete decision record: evidence snapshot, score, recommendation, named approver, timestamp.
- Time to prepare a change pack falls from hours to minutes.
- In shadow mode, the agent's recommendation matches the board's decision at least 85 percent of the time, and every disagreement is reviewed.
- Change failure rate is no worse, and ideally lower, and lead time for low-risk changes improves.
- Zero approvals without a named human, and zero audit findings on the process."

## 2. Requirements and clarification (4 to 14 minutes)

"I will go through nine areas. For each: what I would ask, what I am assuming, and what it means for the design. Please correct my assumptions."

### 2.1 Personas

- **I assume:** three main users, plus two stakeholders. The **developer** wants to know quickly why a release is not ready and exactly what to fix. The **release manager** wants readiness across many releases, the blockers, the conditions and the schedule. The **change board** wants a short, trustworthy decision pack: what changed, the risk tier, the evidence, the rollback plan, and what is outstanding. Auditors and service owners read the record afterwards.
- **Design implication:** one underlying assessment, three renderings. The developer sees a readiness status in the pipeline with the specific failing items. The release manager sees a dashboard and a daily summary. The board gets a decision pack. The facts and the score are identical; the level of detail and framing differ.

### 2.2 Cadence

- **I assume:** event-driven. An assessment runs when a release candidate is built and is re-run whenever its evidence changes. A board pack is produced ahead of each change board meeting, say 24 hours before. Emergency changes run through a fast path.
- **Implication:** the assessment is continuous until a decision is made, and the evidence snapshot is frozen at decision time.

### 2.3 Integration points

- **I assume:** the CI/CD system (builds, pipeline results, artifact digests, provenance), test and quality tools (test results, coverage, static analysis, dependency and security scans), the defect tracker (Jira, with defects linked to the release), the service catalog (service tier, owner), the observability stack (recent incidents, error budget), the change record in the ITSM or Jira Service Management, identity and group data for approvers, and chat or email for approval requests.
- **Implication:** every source sits behind a read-only connector with a timeout and a recorded timestamp and provenance. The workflow depends on the connector interface, not on a vendor.

### 2.4 Channels

- **I assume:** the developer's channel is a status check in the pipeline or pull request. The release manager uses a dashboard plus chat notifications. The board uses a decision pack and approves inside the change record, through an authenticated action, with a chat or email prompt that links to it.
- **Implication:** approvals are never accepted by replying to an email, because that is easy to spoof. The agent has no free-form chat in version 1; a read-only 'ask why' interface for the board is phase 2.

### 2.5 Data and modelling

- **I would ask:** is there an existing change policy and risk matrix, and who owns it?
- **I assume:** there is a written change policy: risk tiers, required approvers by tier, freeze windows, and a list of checks. I do not invent the rules. I encode the organisation's policy as versioned policy-as-code and let the board own changes to it.
- **Implication:** the data model has an evidence bundle, a policy version, a score with per-factor contributions, a recommendation, and an approval and decision record.

### 2.6 Models

- **I assume:** a small or mid-size model hosted in region, used for three jobs: generating the persona-specific brief from structured evidence, extracting structured risk flags from unstructured text such as defect descriptions and release notes (each with a citation), and, later, answering read-only questions. Structured outputs, pinned version, no fine-tuning.
- **The rule I will defend:** the model can add scrutiny but can never reduce risk. It may flag a concern that sends a release to a human, but it cannot lower a score, waive a gate or approve anything. The asymmetry is deliberate: a model error can cost a review, but cannot ship a bad release.

### 2.7 Performance and scale

- **I assume:** about 150 services, about 40 release candidates a day, peaking near 150 before a freeze. Targets: evidence gathered and an assessment produced within 5 minutes of the pipeline completing, a board pack of 30 changes generated in minutes, and approvals prompts sent immediately.
- **Implication:** modest throughput. The challenge is the number of source systems, their rate limits, and consistency, not volume.

### 2.8 Compliance, security, governance

- **I assume:** a regulated bank. That means segregation of duties (the requester cannot approve their own change), an immutable audit trail kept for the required period, least-privilege access, data in region, and personal data limited to names and identities of people acting.
- **Implication:** the agent reads metadata (diff size, files touched, test results, defect fields) rather than sending source code to a model. It uses read-only credentials for evidence and a separate, narrow identity for writing to the change record. Defect text is untrusted input, because anyone can write instructions inside it.

### 2.9 Decision rights: what the agent may and may not do

- **The agent may:** collect evidence, compute the score, recommend, request approvals, chase them, and record decisions.
- **The agent may not:** approve, deploy, waive a gate, change the policy, or edit evidence.
- **Enforcement:** the deployment pipeline independently checks that a valid approval exists for the exact artifact digest before it deploys. The agent informs that check; it is not the check. That separation matters for both safety and audit.

### &#91;PAUSE 1\] (14 to 16 minutes)

"That is the requirements picture. Before I go into the design, are there assumptions you would change, or an area you want to go deeper on?"

**Prepared answers for likely interruptions**

*Pipeline quality gates already exist. Why do we need this?* "Gates answer binary questions inside one system, such as tests passed. They cannot weigh open defects in Jira, the criticality of the service, recent incidents, change size and the freeze calendar together, and they do not collect approvals or produce an audit record. I keep your gates as hard inputs and add the cross-system view, consistent scoring and the record."

*Who is accountable if the agent says go and the release fails?* "The named approver, exactly as today. The agent produces a recommendation with the evidence behind it. Accountability does not move. What improves is that the evidence the approver relied on is complete, consistent and kept, so a post-incident review can see precisely what was known at the time."

*Can the LLM influence the score?* "No. The score and the gates are code. The model writes the brief and may flag concerns to raise scrutiny. It can never lower risk or waive a gate."

## 3. High-level system design (16 to 28 minutes)

### 3.1 Principles

"Four principles drive everything.

1. **Deterministic scoring.** The same evidence and policy version always give the same score. That makes it explainable, replayable and testable.
2. **Unknown is not safe.** Missing, stale or unavailable evidence counts against the release.
3. **Approvals bind to the artifact.** An approval is for a specific build digest. If the evidence or the artifact changes, the approval is invalidated and the assessment re-runs.
4. **The record is the product.** Every decision is reproducible from an immutable snapshot."

### 3.2 Architecture

```
Triggers: pipeline completed, change request created, evidence changed
        |
        v
[Orchestrator (durable workflow)]
        |
        +--> [Evidence collectors, read-only, parallel]
        |      CI/CD | test + quality + security tools | defect tracker
        |      service catalog | observability | change calendar
        |            |
        |            v
        |    [Evidence snapshot: normalised, timestamped, hashed, stored]
        |            |
        |            v
        +--> [Policy engine: hard gates + scored factors, versioned policy-as-code]
        |            |
        |            v
        |    [Recommendation: Go | Go with conditions | No-go, with factor contributions]
        |            |
        +--> [LLM brief generator, no tools: persona views + risk flags with citations]
        |            |
        v            v
[Approval orchestrator: routing matrix, reminders, escalation, expiry]
        |
        v
[Decision recorder: append-only audit store + change record update]
        |
        v
[Gate API: pipeline checks approval valid for this artifact digest]

Every step: OpenTelemetry trace, metrics, audit log, dead-letter queue
```

### 3.3 The flow, step by step

**Step 1: Trigger.** "A release candidate is created when the pipeline completes or when a change request is opened. Re-evaluation triggers when anything in the evidence changes, such as a new commit, a failed re-run, or a new critical defect."

**Step 2: Collect evidence, read-only and in parallel.** "I query each source for the exact artifact and release. From CI/CD: the build, the artifact digest, provenance (was it built by the approved pipeline), and the pipeline stages. From the test and quality tools: results of required suites, pass rate, coverage change, flaky tests, static analysis, and dependency and security scan findings. From the defect tracker: defects linked to this release with severity, age and whether they are regressions. From the service catalog: service tier and owner. From the observability stack: recent incidents on this service and the remaining error budget. From the change calendar: freeze windows and other changes touching the same service in the same window. Change facts: size of the change, services and database migrations touched, whether there is a rollback plan, and which safeguards exist, such as feature flags, canary release and automatic rollback. Each item records its source, its timestamp and a link."

**Step 3: Snapshot and completeness check.** "I assemble the items into one normalised evidence bundle, timestamp it in UTC, compute a hash, and store it immutably. Then a completeness check compares what the policy requires against what arrived. A required item that is missing or too stale becomes an explicit 'evidence missing' finding, which the policy treats as a gate or a risk factor. That is how 'unknown is not safe' is enforced in code."

**Step 4: Score, deterministically.** "The policy engine evaluates two things. **Hard gates** produce a No-go recommendation whenever any one triggers. **Scored factors** produce a risk tier.

Hard gates, for example (the board defines the real list):

- A required test suite failed, or was not run on this exact artifact.
- An open critical or blocker defect is linked to the release.
- A critical or high vulnerability exists with no approved exception.
- The artifact lacks provenance from the approved pipeline.
- No rollback plan for a top-tier service.
- The release falls in a freeze window without an emergency change record.

Scored factors, with weights set by the board:

| Factor | How it is measured |
| --- | --- |
| Change size and breadth | Lines changed, services touched, database migration or infrastructure change |
| Test health | Pass rate, coverage change, flaky test rate |
| Open defects | Count by severity, regressions, age |
| Service criticality | Tier from the service catalog |
| Recent failure history | Change failure rate and incidents on this service recently |
| Error budget | Remaining budget for the service |
| Timing and concurrency | Time of day and week, other changes in flight |
| Safeguards | Feature flag, canary, automatic rollback, tested rollback |

The output is a tier (Low, Medium or High) with each factor's contribution and its evidence shown. I use tiers and visible contributions instead of a single decimal score, because a number like 73.4 implies precision the data does not have."

**Step 5: Recommend.** "Any triggered gate gives **No-go**. No gates and a Low tier gives **Go**, and may qualify for a pre-approved standard-change path. A Medium tier gives **Go with conditions**, listing the conditions, such as a canary release or a named person on standby. A High tier goes to the change board. The recommendation always shows which gate or factors caused it."

**Step 6: The LLM brief and risk flags.** "The model receives the structured evidence, never source code, and produces three things. A brief for each persona. For the developer, the specific items to fix. For the release manager, status, blockers and conditions. For the board, a one-page decision pack covering what changed, the tier, evidence, rollback plan and open items. Second, risk flags extracted from unstructured text, such as a defect description that mentions possible data loss, each with a citation to the source text. Flags route the release to a human reviewer or add a reviewer to the approval list. They do not change the score. Third, every statement in a brief must reference an evidence item. The output is schema-validated and any unsupported claim is removed."

**Step 7: Request approvals.** "The approval matrix is policy, based on tier and service: for example Low needs no human approval because it is pre-approved by policy, Medium needs the release manager and the service owner, High needs the change board plus security if a security flag is present. A durable workflow sends authenticated approval requests with the decision pack, sets reminders, escalates to a delegate if there is no response, and expires requests after a set time. Segregation of duties is enforced: the requester or author of the change cannot approve it."

**Step 8: Record the decision.** "Each response is recorded in an append-only store: the change identifier, artifact digest, evidence snapshot hash, policy version, score and contributions, recommendation, who was asked, who decided, what they decided, their reason, any override of a No-go with the justification, and all timestamps in UTC. A readable summary is written to the change record. I can replay the score from the stored snapshot and policy version and get the same result, which is what lets an auditor verify it."

**Step 9: Gate and drift control.** "The pipeline calls a gate API before deploying and proceeds only if an approval is valid for this exact artifact digest and has not expired. If a new commit, a failed re-run or a new critical defect appears after approval, the approval is invalidated and the assessment re-runs. The agent never deploys."

### 3.4 How this maps to your three prompts

1. **Gather evidence from CI/CD, tests and open defects:** steps 1 to 3, with explicit handling of missing evidence.
2. **Score risk and recommend go or no-go:** steps 4 to 6, with deterministic scoring and an explainable recommendation.
3. **Request approvals and record the decision:** steps 7 to 9, with artifact-bound approvals and an immutable record.

### 3.5 Failure handling

"A connector that times out is retried with backoff. If it still fails, the evidence is marked missing and the policy treats it as risk, so a flaky integration produces a more cautious recommendation, not a falsely clean one. The release manager can attach manual evidence with an attestation, which is recorded as such. The workflow is durable, so a failure mid-way resumes at the failed step, and every step is idempotent so a retry cannot send duplicate approval requests or double-record a decision. Approvers who do not respond are reminded, then escalated to a delegate. If the agent as a whole is down, releases do not bypass control: the existing manual process applies, and the pipeline gate fails closed."

### 3.6 Key decisions and trade-offs

- **Rules over a learned model for the score.** A model might predict failure slightly better, but it is harder to explain, audit and get the board to trust. I start with board-owned rules, back-test them against history, and consider a simple interpretable model run in shadow only after there is enough outcome data. The trade-off is some predictive power for explainability.
- **The model can raise scrutiny but never lower it.** This costs some reviewer time on false alarms. I accept that in exchange for making model error unable to ship a bad release.
- **Tiers with visible factors, not a decimal score.** Less precise, more honest.
- **Approval by authenticated action, not email reply.** Slightly more friction, no spoofing.
- **Fail closed on missing evidence.** Some releases are delayed unnecessarily when a connector breaks. Safer than shipping on unknowns, and the manual attestation path limits the pain.
- **Advisory agent, enforcing gate separate.** Two components to maintain, but a clean separation of recommendation from enforcement, which auditors like.

### &#91;PAUSE 2\] (28 to 31 minutes)

"That is the core design. Where would you like to go deeper: the scoring policy, the approval flow, the LLM's role, or the audit record?"

**Prepared answers**

*How do you set and calibrate the weights?* "The board owns them, and the policy itself goes through change control like code. I start from the existing risk matrix. Then I back-test on a year of historical releases, labelled by outcome: clean, rolled back, caused an incident, or needed a hotfix within 48 hours. I check whether High-tier releases fail more often than Low-tier ones and whether any gate would have caught real failures. I tune weights with the board in the room, and every change creates a new policy version so past decisions stay reproducible."

*Flaky tests will cause false no-go recommendations.* "I track flakiness per test from run history. A test that fails and then passes on re-run with no code change is classed as flaky, reported separately, and does not trigger a hard gate on its own, although a high flaky rate lowers the test-health factor. Required suites on the exact artifact must still pass. I would also publish the flaky list to the owning team, because that is a real quality problem."

*What about emergency fixes?* "There is an expedited path: a fast approval by a named emergency approver, with the assessment and the evidence still recorded, and a post-implementation review created automatically. The agent never blocks an emergency change; it records it and flags that gates were bypassed, with who approved the bypass and why."
