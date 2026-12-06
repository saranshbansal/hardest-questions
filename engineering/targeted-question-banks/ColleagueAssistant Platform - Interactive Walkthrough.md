# ColleagueAssistant and ColleagueAssistantWorkflows — Interactive Walkthrough

*This is written to be talked through out loud, not read silently. It's one continuous narrative with natural stopping points, marked **[PAUSE / SENSE CHECK]**, where I'd stop talking and let you ask questions, challenge an assumption, or ask me to go deeper. Treat those as real pauses. Everything here is distilled from a longer reference paper. If you want the detail behind any claim (exact NFR thresholds, delivery-backlog structure, code-level mechanics), I have it. I'm just not leading with it.*

*Anonymised version: organisation, product, programme and system names have been replaced with generic equivalents. Third-party technology names (AWS AgentCore, Spring Boot) are kept as-is.*

---

## How to use this format (interviewer-friendly)

- **Rule of thumb:** speak for 60–90 seconds, then pause. Never deliver more than 2 minutes without a check.
- **Breadth first, depth on demand:** start with the map, then deep-dive only where the interviewer asks.
- **Signpost:** "I’ll cover this in 3 parts…" so the interviewer knows when to jump in.
- **Hand over control:** after each chunk, offer 2–3 directions.
- **If interrupted:** "Great question—I'll switch to that." Drop the script and answer directly.

**Pause script bank (use verbatim when needed)**
- "Before I go deeper, what would be most useful to focus on: the **user journey**, the **architecture/integrations**, or the **operations/governance**?"
- "Is this the right altitude, or should I zoom into one of these areas?"
- "I can pause there—want to double-click on that, or should I continue?"
- "That was a lot of detail—does that make sense so far?"
- "I can go deeper on design, trade-offs, or failure handling. Which do you prefer?"
- "If you’d like, challenge an assumption and I’ll walk through how I’d handle it."

---

## 1) Anchor (30 sec)

**Context (what this is):** ColleagueAssistant and ColleagueAssistantWorkflows are two cooperating agents that help ABC Org colleagues get access-related help through one conversation.

**The problem (what’s broken today):** ABC Org colleagues ask for help with things that should be simple: "I need access to a reporting tool," "my login isn't working," "how do I get a laptop set up." Today that goes down one of two paths. Either a self-service form in our Access Request System, or a conversation with ColleagueAssistant, our colleague-facing assistant, which often ends with a human picking it up anyway.

**The outcome:** Resolve the dominant, fixable cause of handoffs (wrong access-group selection) by taking vague English, resolving it against a source of truth, and acting—with a safe human confirmation checkpoint before touching real systems.

**[PAUSE / SENSE CHECK]**  
"Before I go deeper, what would be most useful to focus on: the **real user journey**, the **agent architecture/platform choice**, or the **current-state/ops/observability/governance**?"

---

## 2) High-level map (60–90 sec)

**The full picture (3–5 blocks):**

1. **Users & entry point:** ABC Org colleagues talk to **ColleagueAssistant** (the front door / colleague-facing assistant) in one conversation.
2. **Problem signal (data):** 7 months of real ColleagueAssistant conversations (~53,000). "Request new access" = ~890 conversations/month (steady). **1 in 5** needs a human. Dominant cause: colleague doesn't know / gets wrong which access group they need. **Almost 30%** know they need *something* but can't name it. This is a lookup-and-reasoning problem, not a colleague training problem.
3. **Target solution (two agents):** ColleagueAssistant understands intent and delegates when needed to **ColleagueAssistantWorkflows** (reasoning agent). ColleagueAssistantWorkflows does the work: identify app/access needed -> resolve correct access group against real identity directory -> read back for confirmation before doing anything -> raise request through Access Request System API. Colleague never sees the handoff (agent-to-agent delegation). Both are meant to run on **AWS AgentCore**.
4. **Platform & controls:** AgentCore chosen over direct API-gateway calls (no agent layer) and lighter MCP-gateway pattern because regulated org needs human-in-the-loop as a real step type and deep observability (why a decision was made). Preferred direction: internal platform-managed **"Agent as a Service"** wrapping AgentCore (pre-built security, governance, observability) rather than per-use-case direct provisioning.
5. **Current state / operations / value:** Target is AgentCore; production handoff-to-human path underneath reasoning agent is currently a **Spring Boot** application (code-read, not just design docs). Observability has 3 layers (platform out-of-box, business reason-coded handoff signal, governance audit trail still maturing). Ownership sits with **Colleague Platforms Organisation**. Value is confident in problem size (~180 conversations/month need human for this one journey) but not yet confident in financial figure (no validated cost model). Reusable pattern extends to "amend or remove access" (higher handoff rate today).

**[PAUSE / SENSE CHECK]**  
"Is this the right altitude, or should I zoom into one of these areas: the journey, the two-agent design, AgentCore/AaaS decision, current Spring Boot reality, observability, ownership, or ROI?"

---

## 3) End-to-end walkthrough (2 min) — representative "Request new access" journey

**Trigger:** A colleague needs access (e.g., "I need access to a reporting tool") but may not know the correct access group.

### Happy path (target experience)
1. **Colleague starts one conversation with ColleagueAssistant (front door).**  
   - ColleagueAssistant's job is narrow: understand what the colleague wants, then decide whether it can answer that itself or whether the conversation needs to go somewhere smarter.
2. **Agent-to-agent delegation (invisible to colleague).**  
   - ColleagueAssistant hands work to ColleagueAssistantWorkflows. The colleague never sees the handoff. They experience one conversation.
3. **ColleagueAssistantWorkflows reasons and acts (4 steps):**
   - **Step A:** Work out what application or access the colleague means.
   - **Step B:** Resolve the correct access group against the real identity directory.
   - **Step C:** Read that back to the colleague for confirmation before doing anything (**human-in-the-loop checkpoint**; deliberate pause before the agent is allowed to touch a real system).
   - **Step D:** Raise the request through the Access Request System's API.
4. **Outcome:** Request is raised through the Access Request System with the confirmed/correct access group; colleague gets a clear, completed path without unnecessary human handling.

### Handoff-to-human path (when needed, current production reality)
- When the conversation needs a human, the handoff-to-human path underneath the reasoning agent's handoff is a **Spring Boot application** (production today), not AgentCore.
- **How the handoff actually works (from code):** the colleague's own browser opens a direct connection to the live-agent platform and attaches to the *same* conversation the bot was already running, so nothing is lost and nothing restarts.
- **Routing logic:** choosing which human queue to route to (by **region**, **VIP versus standard**, **in hours versus out of hours**) is a real rules engine with its own failure handling.
- **Known gaps found by reading code (not design docs):**
  - A handoff can report "submitted successfully" even when the actual routing silently failed.
  - There is no structured, queryable record of *why* a given colleague was routed to a given queue, only log lines.

### Controls / safety in the flow
- Human confirmation before the agent touches a real system (Step C).
- Separation of "conversation" (ColleagueAssistant) from "reasoning and action" (ColleagueAssistantWorkflows) enables clean human-in-the-loop checkpoint.
- Regulated-org needs: human-in-the-loop as a real step type (not bolted onto UI), and observability deep enough to explain *why* a decision was made.

**[PAUSE / SENSE CHECK]**  
"I can keep going at this level, or double-click on any step—where would you like to dig in: the data/problem sizing, the 4-step reasoning flow, the human handoff implementation/gaps, the AgentCore platform decision, observability, governance/ownership, or value/next journeys?"

---

## 4) Deep-dive modules (pick any; 2–3 min each)

Use this mini-structure for each module: **Context -> How it works -> Key decisions/trade-offs -> Risks/controls/gaps -> Proof/metrics -> Sense check**.

---

### Module A — Problem & data (why this journey first)

**Context (why it matters)**  
The technology only makes sense in light of what's broken today. The goal was to argue from data, not intuition.

**How it works / what the data showed**
- Looked at actual data: **seven months** of real ColleagueAssistant conversations, about **53,000** of them.
- One journey stood out: **"Request new access."**
- Volume: about **890 conversations a month**, steady, not a spike.
- Handoff: **One in five** of those conversations needs a human to finish it.
- Dominant cause (from digging into why): colleague doesn't know, or gets wrong, which access group they actually need.
- **Almost 30%** of that demand comes from colleagues who know they need *something* but can't name it.

**Key decision / interpretation**
- This isn't a colleague training problem. It's a **lookup-and-reasoning problem**.
- That's the shape of problem an AI agent is good at: not "understand vague English," but "take vague English, resolve it against a source of truth, and act."

**Risk/control note**
- The confidence is grounded in real conversation data (7 months, ~53k conversations), not a guess.

**Proof/metrics**
- ~53,000 conversations / 7 months.
- "Request new access": ~890/month, steady.
- 1 in 5 needs human.
- ~30% cannot name the access group they need.
- ~180 conversations/month need human for this one journey (stated later in value section).

**[PAUSE / SENSE CHECK]**  
"Does that answer why this journey first, or should I go deeper on the data confidence / how the dominant cause was identified?"

---

### Module B — Solution architecture (two agents, not one)

**Context (why it matters)**  
This is the architectural decision people most often get slightly wrong when they first hear about it.

**How it works**
- We didn't build "a smarter ColleagueAssistant." We built **two separate agents that hand work to each other**.
- **ColleagueAssistant (front door):** what the colleague actually talks to. Job is narrow: understand what the colleague wants, then decide whether it can answer that itself or whether the conversation needs to go somewhere smarter.
- **ColleagueAssistantWorkflows (reasoning agent, "somewhere smarter"):** does the actual work.
- For the access-request journey, 4 steps:
  1. Work out what application or access the colleague means.
  2. Resolve the correct access group against the real identity directory.
  3. Read that back to the colleague for confirmation before doing anything.
  4. Raise the request through the Access Request System's API.
- The colleague never sees the handoff. They experience one conversation. Underneath, it's **agent-to-agent delegation**.
- Both agents are meant to run on **AWS AgentCore**, AWS's managed platform for hosting and orchestrating agents.

**Key decisions / trade-offs**
- **Split, not one smarter bot:** chosen for reuse and regulated-control.
- **Reuse:** ColleagueAssistantWorkflows isn't built only for access requests. It's meant to be the reasoning layer other colleague journeys route to, so the investment compounds.
- **Regulated-org control (more important):** separating "conversation" from "reasoning and action" makes a clean **human-in-the-loop checkpoint** possible.
- The confirm step isn't a UI nicety. It's a deliberate pause before the agent is allowed to touch a real system.

**Risks/controls**
- Control: confirmation/read-back before raising request through Access Request System API.
- Control: narrow front-door responsibility reduces accidental action-taking in the conversational layer.

**Proof/metrics**
- Design intent proven by concrete 4-step workflow and explicit delegation boundary.
- Reuse hypothesis supported by next journey candidate: "amend or remove access" (higher handoff rate today).

**[PAUSE / SENSE CHECK]**  
"Want me to go one level deeper on the human-in-the-loop design, or push on 'why not just make the LLM smarter instead of adding architecture'?"

---

### Module C — Platform choice (why AgentCore, and why not build this ourselves)

**Context (why it matters)**  
In a regulated organisation, platform choice determines whether safety/observability/governance are native or bolted on.

**How it works (options considered)**
- Looked at three ways to wire ColleagueAssistant to backend systems and AI reasoning:
  1. Call APIs directly through the API gateway with no agent layer.
  2. Use a lighter MCP-gateway pattern.
  3. Use AgentCore.
- Picked AgentCore not because fashionable.

**Key decisions / trade-offs**
- The other two options are weak exactly where a regulated organisation needs strength:
  - **Human-in-the-loop as a real step type** rather than something bolted onto a UI.
  - **Observability deep enough to explain *why* a decision was made**, not just that a call happened.
- Second-layer decision (once AgentCore chosen): provision it yourself per use case, or go through an internal platform-managed **"Agent as a Service"** offering that wraps AgentCore with pre-built security, governance and observability.
- Compared across **eight dimensions**: **security assessment, tool governance, identity, multi-tenancy, CI/CD, observability, network security and time to production**.
- Going direct means every one of those gets re-proven from scratch, per use case.
- With **fifteen-plus teams** across the organisation wanting to build agents, that's **fifteen security assessments instead of one**.
- **Recommendation/direction:** platform-managed route is the one that scales; that's the direction for this migration.

**Risks/controls**
- Controls gained by platform direction: pre-built security, governance, observability, standardized identity/tool governance/multi-tenancy/CI/CD/network posture.
- Risk of direct route: repeated bespoke assurance and slower time to production.

**Proof/metrics**
- 3 options evaluated; 8 dimensions compared.
- 15+ teams => 15 security assessments if direct/per-use-case.

**[PAUSE / SENSE CHECK]**  
"Do you want me to walk through one of those eight dimensions in more depth, or the actual cost difference / trade-off between direct AgentCore and Agent as a Service?"

---

### Module D — Current state vs target (being honest about what's live)

**Context (why it matters)**  
Important to know the difference between what we designed and what's live. Better to surface gaps than let them be found later.

**How it works (reality)**
- Everything described earlier is the *target* architecture.
- What's running in production today, underneath the reasoning agent's handoff-to-human path, is a **Spring Boot application, not AgentCore**.
- This was learned by reading that code rather than taking design documents at face value.

**What the real implementation taught (details design docs didn’t capture)**
- The handoff to a human isn't a clean transfer.
- The colleague's own browser opens a direct connection to the live-agent platform and attaches to the *same* conversation the bot was already running, so **nothing is lost and nothing restarts**.
- Choosing which human queue to route to (by **region**, **VIP versus standard**, **in hours versus out of hours**) is a real rules engine with its own failure handling.

**Key decisions / trade-offs (migration implication)**
- Migration must preserve conversation continuity and routing rules/failure handling behavior, not just "move to AgentCore."
- Need to be explicit about target vs live to avoid false confidence.

**Risks/gaps found (concrete)**
1. A handoff can report **"submitted successfully"** even when the actual routing silently failed.
2. There is **no structured, queryable record of *why*** a given colleague was routed to a given queue, only log lines.

**Proof/metrics / evidence**
- Evidence source: code read (not only design docs).
- Known production behavior: same-conversation attach, rules-engine routing, own failure handling.

**[PAUSE / SENSE CHECK]**  
"This is where I'd expect the sharpest questions. Do you want to go into 'how do you migrate that without breaking it' or 'why wasn't that caught earlier'?"

---

### Module E — Observability (how we know it's working)

**Context (why it matters)**  
Observability is often talked about as one thing. There are three layers here, and the distinction matters.

**How it works (three layers)**

1. **Layer 1 — Platform out-of-the-box (AgentCore):**
   - Because both agents sit on AgentCore, **trace delivery and application logging come out of the box**.
   - Includes: invocation lifecycle, LLM calls and container health.
   - No custom code, moment you deploy.
   - Richer traces (which tool was called, what the model's confidence was, or how a conversation moved through a reasoning graph) take a small amount of instrumentation.
   - That's **two or three lines** in most frameworks, and sometimes nothing at all depending on the framework.

2. **Layer 2 — Business-level observability:**
   - Not "did the system work" but "is the thing we're trying to fix actually getting fixed."
   - That's the handoff rate opened with.
   - Now a **reason-coded signal in production**: when a handoff happens, the system tags why.
   - Examples/reasons: **No access group found, access group not validated, colleague explicitly asked for a person, and so on**.
   - Taxonomy lines up closely with the hypothesis started from (wrong-group selection is dominant driver).
   - Not claimed as coincidence; validation that the problem sized from data shows up the same way in system telemetry.

3. **Layer 3 — Governance/audit (maturing, not solved):**
   - Full audit trail of every AI decision, covering **what it identified, how confident it was, and what a human eventually decided**, with **seven-year retention**.
   - In a regulated environment, "the model said so" will never be an acceptable answer on its own.

**Key decisions / trade-offs**
- Use platform-native tracing/logging for baseline; add small instrumentation for richer traces.
- Treat business outcome telemetry (reason-coded handoff) as primary proof of problem reduction.
- Be explicit that governance audit trail is still maturing rather than solved.

**Risks/controls / gaps**
- Gap: full governance-grade audit trail is not fully solved/mature yet (7-year retention requirement stated as target need).
- Control: reason-coded handoff taxonomy enables targeted improvement and validation.
- Control: platform gives baseline observability by default.

**Proof/metrics**
- 20% handoff figure (1 in 5) becomes watchable metric; reason-coded tags explain why.
- Trace/log baseline available at deploy on AgentCore.

**[PAUSE / SENSE CHECK]**  
"Want a concrete example of a trace, or should I go into 'what's the one observability gap you'd fix first'?"

---

### Module F — Ownership, governance, and delivery (who owns this)

**Context (why it matters)**  
Governance gets less attention than technology, but it determines whether this scales safely.

**How it works / operating model**
- Not a side project.
- Ownership sits with the **Colleague Platforms Organisation**, which holds the pen on every colleague-facing platform in ABC Org, not only ColleagueAssistant and ColleagueAssistantWorkflows.
- Standards this journey must meet (security posture, observability baseline, audit requirements) aren't bespoke to this use case.
- They're inherited from a **platform-level standard** every other reasoning-agent use case also has to meet.
- That gives consistency before a second, third and fourth journey route through the same agent.

**Delivery status / evidence**
- Real initiative with real people attached.
- One signal of momentum rather than intent: **API integration with the Access Request System is already in deployment**, not just on a roadmap slide.
- The **non-functional requirements** for the whole journey are also fully specified, across **ten delivery stories** covering **performance, security, data quality and auditability**.
- Engineering bar is agreed even where building hasn't started.

**Key decisions / trade-offs**
- Platform-level ownership/standards chosen over bespoke per-use-case governance.
- Reuse and consistency prioritized before scaling to more journeys.

**Risks/controls**
- Control: inherited platform standards (security posture, observability baseline, audit requirements).
- Control: NFRs specified across 10 delivery stories (performance, security, data quality, auditability).
- Risk to watch: organisational priority shifts (sense-check prompt below).

**Proof/metrics**
- API integration with Access Request System already in deployment.
- 10 delivery stories of NFRs fully specified.

**[PAUSE / SENSE CHECK]**  
"Would you like to go deeper on named sponsors/people, or 'what happens if the organisation's priorities shift'?"

---

### Module G — Value, confidence, and reuse (what this is worth)

**Context (why it matters)**  
Need to be direct about where confidence is strong and where there is a gap.

**How it works / value logic**
- Confident about size of the problem.
- Roughly **180 conversations a month** need a human for this one journey.
- Dominant, fixable cause is wrong access-group selection.
- Comes from **seven months of real conversation data**, not a guess.

**Key decisions / trade-offs (how to communicate value honestly)**
- Not confident yet about financial figure because no validated cost model.
- Missing inputs for cost model: **loaded cost per agent-hour, the run cost of the LLM calls, and a realistic target for how far the handoff rate should fall**.
- Better to state the gap than give a number that sounds precise and isn't.

**Shape of return (what is confident)**
- Not "we automated one form."
- Reasoning agent is designed to be reused.
- Same **lookup-and-validate pattern** that fixes new-access requests applies directly to **"amend or remove access"**, which has a **higher handoff rate today** than the journey started with.
- First use case is a **proof point for a reusable capability**, not a one-off win.

**Risks/controls**
- Risk: overstating ROI without cost model.
- Control: transparent assumptions and explicit missing inputs.

**Proof/metrics**
- ~180 conversations/month need human (this journey).
- 7 months real data.
- Next journey candidate: "amend or remove access" has higher handoff rate today.

**[PAUSE / SENSE CHECK]**  
"Do you want to explore 'what would change your confidence in the cost model' or 'what's the next journey after this one'?"

---

### Module H — Evaluation and keeping it healthy (closing the loop)

**Context (why it matters)**  
This decides whether it is a one-time project or a living platform.

**How it works**
- Every AI decision that affects an access request is logged so it can be reviewed afterwards, not just trusted in the moment.
  - Logged fields/examples: **which application was identified, which group was recommended, how confident the model was**.
- **Monthly reporting cycle** tracks **handoff rate, success rate and resolution time** as ongoing numbers.
  - Meaning: the **20%** figure opened with becomes something we watch move, ideally downward, rather than a number quoted once.
- **Daily reconciliation step** checks requests the agent raised against what actually landed in the downstream fulfilment system, specifically to catch drift between "the agent thinks it worked" and "it actually worked."
- There is also a **documented, platform-supported third-party tool** for deeper tracing and evaluation of the agent's reasoning, sitting alongside the AWS-native tracing.
- Whether we adopt it for this use case is still an **open decision**, and stated plainly.

**Key decisions / trade-offs**
- Prioritize reviewability and ongoing measurement over one-time launch claims.
- Keep reconciliation to detect agent-vs-fulfilment drift.
- Be transparent about open tooling decision (third-party tracing/eval tool).

**Risks/controls**
- Control: decision logging for after-the-fact review.
- Control: monthly reporting on handoff/success/resolution.
- Control: daily reconciliation against downstream fulfilment system.
- Risk/gap: third-party deeper tracing/eval adoption still undecided.

**Proof/metrics**
- 20% baseline to track downward.
- Monthly reporting cadence; daily reconciliation cadence.
- Logged decision attributes: application identified, group recommended, confidence.

**[PAUSE / SENSE CHECK]**  
"Do you want to go deeper on evaluation design, reconciliation failure handling, or how we would use the third-party tracing/eval tool if we adopt it?"

---

## 5) Wrap-up (30 sec)

**Summary (one sentence, as given):**  
"If I had to sum it up in one sentence: we found a real, quantified problem in how colleagues get access to things; we're solving it with two cooperating agents rather than one bigger bot; we're building on a platform that gives us governance and observability by default rather than bolting them on later; and we're open about which parts are live today and which are still the target."

**Impact / outcomes to watch**
- Reduce human handoffs for "Request new access" (baseline: 1 in 5 / ~180 per month for this journey).
- Improve correct access-group resolution (dominant cause).
- Reuse the same lookup-and-validate pattern for next journeys (e.g., "amend or remove access", higher handoff rate today).

**Main trade-off**
- Simpler colleague experience (one conversation) vs. more architecture/governance behind the scenes (two agents, platform controls, auditability, migration from Spring Boot handoff path to target AgentCore architecture).

**What’s next / open gaps (transparent)**
- Migrate from current Spring Boot handoff path to target AgentCore architecture without breaking continuity/routing behavior.
- Fix known gaps: false "submitted successfully" on silent routing failure; no structured queryable routing-reason record (only logs).
- Mature governance audit trail (what identified, confidence, human decision, 7-year retention).
- Build validated cost model (loaded agent-hour cost, LLM run cost, realistic handoff-reduction target).
- Decide whether to adopt documented platform-supported third-party tracing/evaluation tool.

**[PAUSE / SENSE CHECK]**  
"Happy to go deeper into a specific failure scenario, design decision, or metric if that’s helpful. Which thread do you want to pull: migration, observability gaps, cost model, or the next journey?"
