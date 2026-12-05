<div align="center">

<pre>
\                           /    
 \                         /     
  \                       /      
   ]                     [    ,'|
   ]                     [   /  |
   ]___               ___[ ,'   |
   ]  ]\             /[  [ |:   |
   ]  ] \           / [  [ |:   |
   ]  ]  ]         [  [  [ |:   |
   ]  ]  ]__     __[  [  [ |:   |
   ]  ]  ] ]\ _ /[ [  [  [ |:   |
   ]  ]  ] ] (#) [ [  [  [ :===='
   ]  ]  ]_].nHn.[_[  [  [       
   ]  ]  ]  HHHHH. [  [  [       
   ]  ] /   `HH("N  \ [  [       
   ]__]/     HHH  "  \[__[       
   ]         NNN         [       
   ]         N/"         [       
   ]         N H         [       
  /          N            \      
 /           q,            \     
/                           \    
</pre>

# Hardest Questions

**A curated question bank for senior, staff, and principal engineers.**

*212 questions and 16 end-to-end system design deep dives — the ones that test reasoning, trade-offs, and leadership judgment, not trivia.*

[![Stars](https://img.shields.io/github/stars/saranshbansal/hardest-questions?style=for-the-badge&logo=github&color=181717)](https://github.com/saranshbansal/hardest-questions/stargazers)
[![Forks](https://img.shields.io/github/forks/saranshbansal/hardest-questions?style=for-the-badge&logo=github&color=181717)](https://github.com/saranshbansal/hardest-questions/forks)
[![Last commit](https://img.shields.io/github/last-commit/saranshbansal/hardest-questions?style=for-the-badge)](https://github.com/saranshbansal/hardest-questions/commits/main)
[![Questions](https://img.shields.io/badge/questions-212-6f42c1?style=for-the-badge)](#at-a-glance)
[![Deep dives](https://img.shields.io/badge/deep%20dives-16-0ea5e9?style=for-the-badge)](#in-depth-system-design-solutions)

[**Engineering track**](#engineering-track) · [**System design deep dives**](#in-depth-system-design-solutions) · [**TPM track**](#technical-program--project-management-track) · [**Atlassian FDE bank**](#atlassian-principal-fde-bank) · [**How to practice**](#how-to-use-this-bank)

</div>

---

> The hardest interviews don't have a single right answer. They test whether you can find the requirements, name the trade-offs, and defend a decision under pressure. This bank is built around that: one canonical home per question, evaluator-grade guidance, and full deep dives for the systems that deserve them.

## Table of Contents

- [Hardest Questions](#hardest-questions)
  - [Table of Contents](#table-of-contents)
  - [Why This Bank](#why-this-bank)
  - [At a Glance](#at-a-glance)
  - [How to Use This Bank](#how-to-use-this-bank)
  - [Repository Map](#repository-map)
  - [Engineering Track](#engineering-track)
  - [In-depth System Design Solutions](#in-depth-system-design-solutions)
  - [Technical Program / Project Management Track](#technical-program--project-management-track)
  - [Atlassian Principal FDE Bank](#atlassian-principal-fde-bank)
  - [Anatomy of a Question Card](#anatomy-of-a-question-card)
  - [Contributing](#contributing)
  - [License](#license)

## Why This Bank

- **One canonical home per question.** Questions are filed by reusable concept, not duplicated across companies. The original interview source — Atlassian, NVIDIA, or Booking.com — is retained inside each file as context.
- **Built for senior, staff, and principal loops.** No trivia. The focus is architecture judgment, ambiguity, trade-offs, failure modes, and leadership scope.
- **Guidance is a scaffold, not a script.** Every card includes what the question tests, evaluator signals, and an example strong answer you adapt to your own experience.
- **Depth when a card isn't enough.** Sixteen end-to-end system design deep dives go from requirements to architecture, data, APIs, and failure handling.
- **Three role tracks.** Engineering, technical program/project management, plus a targeted Principal Forward-Deployed Engineer bank.

## At a Glance

| | |
| :-- | :-- |
| Interview questions | **212** across 8 engineering areas and 3 TPM competencies |
| System design deep dives | **16** guides (IDS-001 → IDS-016) |
| Targeted question bank | **Atlassian Principal FDE** — 12 sections |
| Source interviews | Atlassian · NVIDIA · Booking.com |
| Card format | Collapsible Markdown with stable serial IDs (`Q###`, `SD-F###`, `TPM-*`) |
| Content | **5,400+** lines of Markdown |

## How to Use This Bank

1. **Choose a concept and answer aloud before opening the card.** Retrieval first, guidance second.
2. **State requirements and constraints** before proposing any solution.
3. **Make trade-offs explicit:** consistency vs. availability, latency vs. cost, speed vs. maintainability.
4. **For design questions, go past the happy path:** failure modes, observability, rollout, and rollback.
5. **Replace the model answer with your experience:** your metrics, your incidents, your decisions.

```mermaid
flowchart LR
    A["Pick a concept"] --> B["Answer aloud<br/>before reading"]
    B --> C["Open the card<br/>and compare"]
    C --> D["Note gaps and<br/>trade-offs missed"]
    D --> E["Revisit in 48 hours"]
    E --> A
    style A fill:#eef2ff,stroke:#6366f1
    style E fill:#ecfdf5,stroke:#10b981
```

## Repository Map

```text
hardest-questions/
├── README.md
├── banner.jpeg
├── engineering/
│   ├── coding-and-data-structures.md                 # 30 questions
│   ├── applied-system-design-case-studies.md         # 30 questions
│   ├── system-design-fundamentals-and-patterns.md    # 52 questions
│   ├── distributed-systems-and-reliability.md        # 20 questions
│   ├── data-and-storage.md                           # 10 questions
│   ├── frontend-and-platform-engineering.md          # 10 questions
│   ├── gpu-parallelism-and-hardware.md               # 20 questions
│   ├── technical-leadership-and-behavioral.md        # 10 questions
│   ├── in-depth-system-design-solutions/             # 16 deep-dive guides (IDS-001…016)
│   └── targeted-question-banks/
│       └── atlassian-principal-fde-interview-questions.md
└── technical-program-manager/
    ├── technical-credibility.md                      # 10 questions (TPM-T)
    ├── programme-management.md                       # 10 questions (TPM-P)
    └── agile-and-ways-of-working.md                  # 10 questions (TPM-A)
```

## Engineering Track

**182 questions** for senior, staff, and principal engineers. Each concept file uses compact, collapsible Q&A cards; open a card to reveal the interview prompts, follow-ups, evaluator guide, and a worked strong answer. The `Q###`-style serial numbers make a specific question easy to reference.

| | Concept | Questions | Coverage |
| :--: | :-- | ---: | :-- |
| ◈ | [Coding and data structures](engineering/coding-and-data-structures.md) | 30 | Algorithms, data structures, coding fundamentals, and performance |
| △ | [Applied system design case studies](engineering/applied-system-design-case-studies.md) | 30 | Product/SaaS platforms, infrastructure and ML systems, fraud/risk, and applied architecture decisions |
| ◇ | [System design fundamentals and patterns](engineering/system-design-fundamentals-and-patterns.md) | 52 | Requirements, reusable platform patterns, data flows, resilience, security, traffic management, and interview judgment |
| ≋ | [Distributed systems and reliability](engineering/distributed-systems-and-reliability.md) | 20 | Networking, consistency, failure modes, observability, and scale |
| ▦ | [Data and storage](engineering/data-and-storage.md) | 10 | SQL, schemas, indexing, partitioning, migrations, and analytics |
| ◌ | [Front-end and platform engineering](engineering/frontend-and-platform-engineering.md) | 10 | JavaScript, rendering, design systems, performance, and technical debt |
| ◉ | [GPU, parallelism, and hardware](engineering/gpu-parallelism-and-hardware.md) | 20 | CUDA, GPU systems, memory, hardware/software boundaries, and digital logic |
| ✦ | [Technical leadership and behavioral](engineering/technical-leadership-and-behavioral.md) | 10 | Influence, mentoring, judgment, communication, and principal-level scope |

## In-depth System Design Solutions

The [`engineering/in-depth-system-design-solutions/`](engineering/in-depth-system-design-solutions/) directory contains **16 architecture chapters** — one Markdown guide per system. Each is a senior/staff/principal-level walkthrough (framing, requirements, architecture, data and APIs, deep dives), built for deep preparation rather than a quick card.

| ID | Solution guide | Coverage |
| :-- | :-- | :-- |
| IDS-001 | [Design Twitter](engineering/in-depth-system-design-solutions/design-twitter.md) | Social graph, posts, hybrid timelines, search, and notifications |
| IDS-002 | [Design Aarogya Setu](engineering/in-depth-system-design-solutions/design-aarogya-setu.md) | Consent, privacy-preserving architecture, and scale to millions |
| IDS-003 | [Design a load balancer](engineering/in-depth-system-design-solutions/design-load-balancer.md) | L4/L7 forwarding, sticky sessions, and health checks |
| IDS-004 | [Design a URL shortener](engineering/in-depth-system-design-solutions/design-url-shortener.md) | Short-code generation, collision handling, and analytics |
| IDS-005 | [Design a logging system](engineering/in-depth-system-design-solutions/design-logging-system.md) | Durable ingestion, streaming, storage, and query interfaces |
| IDS-006 | [Design Google Play Store](engineering/in-depth-system-design-solutions/design-google-play-store.md) | App publishing, delivery, versioning, and rollout strategies |
| IDS-007 | [Design Zoom car app LLD](engineering/in-depth-system-design-solutions/design-zoomcar-app-lld.md) | Domain objects, state machines, and rental workflows |
| IDS-008 | [Design an e-commerce platform](engineering/in-depth-system-design-solutions/design-e-commerce-platform.md) | Marketplace, payments, inventory, and fulfillment |
| IDS-009 | [Design a recommendation system](engineering/in-depth-system-design-solutions/design-recommendation-system.md) | Offline models, online serving, feedback loops, and diversity |
| IDS-010 | [Design an order management system](engineering/in-depth-system-design-solutions/design-order-management-system.md) | Order lifecycle, state transitions, and vendor integration |
| IDS-011 | [Design an app for waste management](engineering/in-depth-system-design-solutions/design-waste-management-app.md) | Scheduling, routing, and resource optimization |
| IDS-012 | [Design a library management system LLD](engineering/in-depth-system-design-solutions/design-library-management-system-lld.md) | Inventory, checkouts, and reservations |
| IDS-013 | [Design a warehouse management system](engineering/in-depth-system-design-solutions/design-warehouse-management-system.md) | Storage, picking, packing, and shipment tracking |
| IDS-014 | [Design a parking-lot reservation system](engineering/in-depth-system-design-solutions/design-parking-lot-reservation-system.md) | Availability, pricing, and real-time updates |
| IDS-015 | [Design a real-time inventory tracking system](engineering/in-depth-system-design-solutions/design-real-time-inventory-tracking-system.md) | Event streams, analytics, and alerting |
| IDS-016 | [Design a rating system for an e-commerce site](engineering/in-depth-system-design-solutions/design-ecommerce-rating-system.md) | Consensus, fraud detection, and display logic |

## Technical Program / Project Management Track

**30 questions** for technical program managers and project leads, organized into three core competencies. Kept separate from the engineering bank because they emphasize delivery, stakeholder judgment, and programme scope.

| Concept | Questions | Coverage |
| :-- | ---: | :-- |
| [Technical credibility](technical-program-manager/technical-credibility.md) — `TPM-T` | 10 | APIs, releases, architecture awareness, data, security, and production readiness |
| [Programme management](technical-program-manager/programme-management.md) — `TPM-P` | 10 | Recovery, ambiguity, prioritisation, stakeholders, ownership, and vendors |
| [Agile and ways of working](technical-program-manager/agile-and-ways-of-working.md) — `TPM-A` | 10 | Programme setup, ceremonies, speed vs. quality, estimation, scaling, and influence |

## Atlassian Principal FDE Bank

A dedicated, role-specific bank for the **Principal Forward-Deployed Engineer** loop at Atlassian. It is separate from the 212-question core and covers the job profile, applied AI, enterprise integrations, and Atlassian-specific context.

[**Open the full bank →**](engineering/targeted-question-banks/atlassian-principal-fde-interview-questions.md)

- Role fit and forward-deployed mindset
- Applied AI, LLMs, and agents
- Evaluation, monitoring, and continuous improvement
- Integrations, APIs, and enterprise architecture
- Data-driven solution development
- Risk, privacy, and compliance
- Leadership, influence, and mentoring
- Behavioral and values (Atlassian's five values)
- Atlassian history, products, and strategy
- Case scenarios (practice out loud)
- Questions to ask them
- Core AI concepts: parameters, frameworks, and tooling

## Anatomy of a Question Card

Most questions are collapsed by default so you can attempt them before seeing guidance. Each card follows the same shape:

- **Prompt** — the question as it would be asked, usually with a stable serial ID.
- **Interview prompts** — the sub-questions an interviewer will use to go deeper.
- **Follow-up** — the redirect that separates memorized answers from real judgment.
- **What this tests** — the signal behind the question.
- **Evaluator guide** — what strong candidates mention, plus red flags.
- **Example strong answer** — a scaffold to adapt, not a script to recite.
- **Code examples** — where relevant, especially for coding and data-structure questions.

## Contributing

- **Add each question to the most specific concept file** rather than duplicating it across tracks.
- **Keep serial IDs unique and stable** (`Q###`, `SD-F###`, `TPM-T/P/A###`, `IDS-###`).
- **Follow the card anatomy** above so every question stays evaluable.
- **Name the source interview** when it is known, and keep guidance technology-agnostic where possible.
- **Open an issue or PR** with the question, the signal it tests, and an example strong answer.

## License

No license has been added yet. Until one is chosen, treat the content as shared for personal interview preparation. If you'd like to reuse or redistribute it, please open an issue.

---

<div align="center">

**If this bank helped you reason through a hard interview, ⭐ the repo — it helps others find it.**

Maintained by [Saransh Bansal](https://github.com/saranshbansal)

</div>
