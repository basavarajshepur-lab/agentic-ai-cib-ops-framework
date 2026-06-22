# Agentic AI for CIB Operations
## A Product Manager's Architecture Decision Framework

*By Basavaraj Shepur | Senior AI Product Manager | [linkedin.com/in/basavarajshepur](https://linkedin.com/in/basavarajshepur)*

---

## The Problem This Framework Solves

Every Corporate Investment Bank (CIB) operations team is being asked the same question: where should we deploy AI first, and which architecture should we use?

The answer is not "agentic AI everywhere." It is not "LLMs for everything." It is a deliberate mapping of problem type to architecture — because a RAG system that excels at regulatory document lookup will fail catastrophically as an autonomous trade settlement agent, and an agentic pipeline sized for exception triage is overengineered for document classification.

This framework is built from hands-on experience shipping Generative AI in regulated banking production: LLM-based metadata automation, agentic workflow orchestration, and ML anomaly detection at Deutsche Bank CDO, and AI-driven operations transformation at LSEG serving 1,000+ institutional clients.

---

## Part 1: CIB Operations Problem Taxonomy

Eight use cases ranked by AI ROI and implementation complexity. Start where impact is high and complexity is manageable.

| Use Case | Volume | Current State | AI ROI | Complexity |
|---|---|---|---|---|
| Trade exception triage | Very High | 80% manual pattern-matching | Very High | Medium |
| Regulatory reporting validation | High | Manual checklist review | High | Medium |
| Client onboarding document review | High | Manual data extraction | High | Medium |
| Nostro reconciliation break classification | High | Rule-based + manual | High | Medium |
| ISDA / contract clause extraction | Medium | Manual legal review | High | High |
| Corporate actions processing | Medium | Semi-automated, error-prone | Medium | Medium |
| Collateral eligibility assessment | Medium | Rule-based engines | Medium | High |
| Counterparty credit monitoring | Low | Analyst-driven | Medium | High |

**Phase 1 priority:** Trade exception triage + regulatory reporting validation. High volume, well-defined problem structure, strong human-in-the-loop governance story for regulators.

---

## Part 2: Architecture Decision Framework

The four architectures available, when each one is the right choice, and what to watch for.

---

### Architecture 1: RAG (Retrieval-Augmented Generation)
**Best for:** Problems where the answer exists in documents and the task is retrieval + synthesis.

**CIB operations fit:**
- Regulatory reporting: "Does this submission satisfy BCBS 239 Principle 4?" retrieves the relevant regulatory text and evaluates the submission against it.
- ISDA (International Swaps and Derivatives Association) clause lookup: "What are the termination provisions in this agreement?" retrieves and summarises the relevant clause.
- SOP (Standard Operating Procedure) retrieval for exception triage: agent retrieves the resolution SOP for a specific exception type before recommending action.

**Decision criteria for RAG:**
- Answer exists in a known document corpus (SOPs, regulations, contracts)
- The question is relatively bounded (not open-ended reasoning)
- Low tolerance for hallucination (RAG anchors to source, reduces invention)
- Audit requirement: you need to cite the source for every answer

**Watch for:** Chunk size and retrieval quality are everything. Poor chunking produces answers that sound confident but miss the relevant passage. Embed domain-specific terminology in the index, not just general semantic similarity.

**Latency / cost profile:** Medium latency (retrieval adds 200–800ms). Low-medium cost per query depending on corpus size.

---

### Architecture 2: Fine-tuning
**Best for:** High-volume classification tasks where speed and consistency matter more than reasoning transparency, and you have labelled examples.

**CIB operations fit:**
- Trade exception classification: given enough labelled historical exceptions, a fine-tuned classifier outperforms a prompted LLM on speed and consistency.
- Document type classification: routing incoming documents (SWIFT messages, confirmations, term sheets) to the correct processing workflow.
- Regulatory flag detection: tagging transactions or positions that require elevated scrutiny.

**Decision criteria for fine-tuning:**
- Task is classification, not generation
- You have 500+ labelled examples per class
- Latency requirement is tight (sub-100ms)
- The domain vocabulary differs significantly from general LLM training data (financial instruments, legal terms)

**Watch for:** Fine-tuning locks you into a static model version. Any regulatory change or new exception type requires re-labelling and retraining. Build a re-evaluation trigger into the product definition (e.g., retrain when accuracy drops below threshold, or when a new exception type accounts for >5% of volume).

**Latency / cost profile:** Lowest latency of the four architectures. Highest upfront labelling cost; lowest per-query cost at volume.

---

### Architecture 3: Agentic Orchestration
**Best for:** Multi-step problems where the AI needs to plan, retrieve information, take conditional actions, and respond to what it finds along the way.

**CIB operations fit:**
- Trade settlement exception triage: agent receives exception, determines exception type, retrieves relevant SOP, assesses resolution options, recommends action, escalates to human when confidence is below threshold.
- KYC/AML entity investigation: agent determines which databases to query based on entity type, synthesises findings across sources, produces structured risk assessment.
- Regulatory change impact assessment: agent reads a new FCA publication, identifies affected product areas, generates product requirement changes, routes to relevant POs.

**Decision criteria for agentic orchestration:**
- The problem requires multiple steps where each step informs the next
- The AI needs to make conditional decisions about which tools to call
- The output is a structured recommendation or action, not just an answer
- Human-in-the-loop at the end of the chain (not mid-chain, which creates latency and UX problems)

**Watch for:** Agentic pipelines accumulate errors across steps. A 90% accurate step 1 feeding a 90% accurate step 2 feeding a 90% accurate step 3 produces a 73% accurate overall output. Test each agent step independently before testing the chain. Define a maximum step count (depth limit) to prevent runaway loops.

**Latency / cost profile:** Highest latency (3–15 seconds per agentic run depending on tool-call count). Highest per-query cost. Justified where manual alternative takes minutes to hours.

---

### Architecture 4: MCP-Based Tool-Calling
**Best for:** Connecting LLMs to live systems (databases, APIs, internal tools) where the data changes frequently and cannot be indexed in a static RAG corpus.

**CIB operations fit:**
- Live position queries: "What is our current net exposure to Counterparty X across all products?" requires querying live risk systems, not a static document.
- Real-time trade status: exception agent that needs to query the trade lifecycle system for current settlement status before recommending an action.
- Regulatory threshold monitoring: agent that checks live positions against regulatory reporting thresholds and triggers alerts.

**Decision criteria for MCP tool-calling:**
- Data source is live and changes frequently (positions, prices, settlement status)
- The LLM needs to query internal systems that cannot be indexed
- You control the tool schema and can constrain what the LLM can and cannot do

**Watch for:** Tool-calling grants the LLM access to live systems. The permission model for each tool is a product decision, not an engineering decision. Define explicitly: which tools can the agent call without human approval? Which require human confirmation before execution? This is the responsible AI design question, not just a security question.

**Latency / cost profile:** Depends on the tools called. Network latency of downstream systems adds to LLM latency.

---

## Part 3: Governance Framework for Regulated Production

The five controls that move AI from proof of concept to CCO sign-off. These are not optional in a regulated environment — they are the product definition.

| Control | What It Does | Regulatory Question It Answers |
|---|---|---|
| Confidence Gate | Blocks AI output below a defined threshold; routes to human review | "How do you know when to trust it?" |
| Audit Chain | Append-only log: input hash, output, confidence, model version, prompt hash | "Show me everything it decided." |
| HITL Queue | Human review queue for low-confidence outputs and escalated decisions; override requires documented reason | "Who reviews it when it's wrong?" |
| Drift Monitor | Tracks output distribution weekly vs. 30-day baseline; alerts on behavioural shift | "How do you know it is still working?" |
| Explainability Wrapper | Structured reasoning alongside every decision — not "the AI decided" but "the AI decided X because Y, with Z as the key evidence" | "Why did it decide that?" |

**Implementation principle:** Build these controls into the definition of done for every AI feature, not as a post-launch audit. A CCO who asks these five questions and gets five clear answers will approve a production deployment. One who cannot get a straight answer will block it indefinitely.

---

## Part 4: Phased Rollout Strategy

The pattern that works in regulated banking: prove the controls before proving the accuracy.

### Phase 1 — Controlled Shadow Mode (weeks 1–8)
AI runs in parallel with existing manual process. AI recommendations are logged but not acted on. Ops team completes their normal workflow. After each decision, compare AI recommendation to human decision.

**Success criteria:** AI agrees with human decision on >85% of straight-through cases. HITL gate correctly identifies the remaining 15% that require human review.

**Product metrics:** Agreement rate by exception type, confidence score distribution, false escalation rate (AI escalated when human would have resolved straight-through).

### Phase 2 — Supervised Production (weeks 9–20)
AI recommendation is shown to ops analyst before they make their decision. Analyst can accept or override. Override reasons are logged.

**Success criteria:** Override rate <20%. Override rate decreasing week over week. No AI-recommended actions that caused downstream errors when accepted.

**Product metrics:** Override rate, override reasons by category, analyst time-to-decision (should decrease), error rate on AI-accepted decisions.

### Phase 3 — Autonomous with HITL Gates (week 21+)
AI acts autonomously on high-confidence straight-through decisions. HITL gates route everything else to human review. Thresholds are calibrated from Phase 2 override data.

**Success criteria:** Straight-through rate >60%. HITL queue manageable by existing team (not creating new backlog). No regulatory findings from AI-handled decisions.

**Product metrics:** Straight-through rate, HITL queue volume, SLA compliance, cost per exception handled.

---

## Part 5: PM Metrics Framework

**Operations efficiency:**
- Straight-through rate: % of exceptions resolved by AI without human intervention
- Time-to-resolution: median time from exception creation to resolution (AI path vs. manual path)
- Cost per exception: total cost / exceptions handled (AI reduces marginal cost to near-zero for straight-through)

**AI quality:**
- Agreement rate (Phase 1): AI vs. human decision alignment
- Override rate (Phase 2+): human overrides as % of AI recommendations presented
- False escalation rate: AI escalated when straight-through was correct (measures over-caution)
- False confidence rate: AI was confident but wrong (measures under-caution; the dangerous failure mode)

**Governance:**
- HITL queue resolution time: time from AI escalation to human decision (measures governance burden)
- Audit chain completeness: % of AI decisions with full audit trail (must be 100%)
- Drift alert frequency: how often the drift monitor fires (increasing frequency signals model degradation)

**Business outcome:**
- Ops headcount redeployment: specialists freed from pattern-matching to higher-value investigation work
- Regulatory finding rate: errors that surface in regulatory review (must be zero or declining)
- CSAT of ops team using the AI system (adoption and trust, not just adoption)

---

## About the Author

Basavaraj Shepur is a Senior AI Product Manager with 14+ years in financial services AI, data platforms, and operations transformation. He shipped Generative AI into regulated banking production at Deutsche Bank CDO, delivered the responsible AI governance framework that earned CCO sign-off, and led one of the largest AI-driven operations transformations in financial content at LSEG — scaling a 208-specialist function to a team of 10 at 90%+ accuracy.

Open to conversations about agentic AI strategy for banking operations.

[LinkedIn](https://linkedin.com/in/basavarajshepur) | [GitHub](https://github.com/basavarajshepur-lab)
