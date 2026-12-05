# PRD: Workshop-to-Backlog Agent
  
| | |
|---|---|
| **Author** | Olga Lachowska |
| **Status** | Approved |
| **Last updated** | 2026-12-06 |
 
---
 
## 1. TL;DR
 
<!--
3–4 zdania. Ktoś, kto przeczyta tylko to, ma wiedzieć:
dla kogo, jaki problem, co robi rozwiązanie, jak zmierzysz sukces.
Napisz to NA KOŃCU, gdy reszta będzie gotowa.
-->
 
## 2. Problem Statement
 
After a long workshop covering multiple topics, the team is left with three separate sources: individual notes, the workshop presentation and the meeting transcript. Consolidating these into a coherent set of requirements is slow, manual work, and the more topics the workshop covers, the more time it takes.
The cost is not only time. In my experience as a Business Analyst, when a workshop branches into many parallel threads, some issues are simply forgotten. They are raised in discussion but never make it into the documented requirements. These gaps typically surface much later, during implementation or testing, when they are significantly more expensive to address.
 
## 3. Target Users
 

### Primary persona: Business Analyst
The Business Analyst is the main user of the tool. After a workshop, they are responsible for consolidating notes, the presentation and the transcript into a structured set of requirements. The tool supports them in this step, but the BA remains the owner of the output: they review, correct and approve the generated backlog items.

### Secondary personas: consumers of the output
A well-structured workshop summary also benefits the wider team working on the Product Backlog:
Product Owner: gets a clear, prioritizable set of user stories and a list of open questions to clarify with stakeholders.
Tech Lead: can assess technical scope, dependencies and risks earlier, based on a complete picture of what was agreed.
Developers: work with requirements that are traceable to the original discussion, which reduces ambiguity and back-and-forth during implementation.


## 4. Current Process (As-Is)
 
```mermaid
flowchart LR
  A[Workshop] --> B[Notes / Workshop materials / Meeting Transcript] --> C[Manual synthesis] --> D[User stories] --> E[Jira]
```
 
 
## 5. Goals & Success Metrics
 
<!--
Rozdziel dwa typy metryk. To pokazuje, że rozumiesz produkty AI.
Każda metryka: definicja + jak mierzysz + wartość docelowa.
-->
 
### 5.1 Product goals
 
| Goal | Metric | Target | How measured |
|---|---|---|---|
| Reduce requirements drafting time | Time to produce a rebiewed list of requirements | 80% reduction vs. manual process | Timed comparison: manual synthesis vs. tool-assisted on the same test transcripts |
| Prevent forgotten requirements | Number of discussed topics missing from the final backlog | Major reduction compared to the manual process | Comparison against gold standard (links to 5.2: coverage) |
| Result is usble without high time investment  | % of generated stories accepted with no or minor edits | ≥80% | Tracked in statistics report |

### 5.2 AI quality metrics
 
| Metric | Definition | Target | How measured |
|---|---|---|---|
| Requirement coverage | Gold-standard requirements found by the agent ÷ all gold-standard requirements | ≥ 85% | Matching output to gold standard (LLM-as-judge, spot-checked manually) |
| Hallucination rate | Stories with no supporting fragment in the source materials ÷ all generated stories | ≤ 50% | Automatic check: each story must cite a source; citations verified against the transcript |
| Open-question recall | Unresolved issues identified by the agent ÷ unresolved issues in gold standard | ≥ 80% | Comparison to gold standard |
| Contradiction detection | Conflicts between sources (e.g. notes vs. transcript) flagged by the agent ÷ conflicts planted in test data | ≥ 70% | Test transcripts with deliberately planted contradictions |

 
## 6. Non-Goals
 
- **Audio transcription:** the tool works on existing text transcripts, which are already produced automatically by common meeting tools (e.g. Teams, Zoom). Speech-to-text is a separate, solved problem and does not contribute to the core value of the product: analysing and consolidating requirements. May be added later via an existing speech-to-text service.
- **Automatic write to Jira without human approval:** in the early phase of the system, human review of every generated item is essential to assess the usefulness of the output and to identify where the agent makes errors or hallucinates. Feedback from this review (accepted / edited / rejected items) also feeds back into evaluation and prompt improvement. Partial automation may be considered later, once quality metrics consistently meet their targets.
 
## 7. Proposed Solution (To-Be)
 
### 7.1 User journey

1. After the workshop, the BA uploads the notes, presentation and transcript to the AI tool.
2. The BA selects or adjusts the guidelines (user story template, Definition of Ready, project context, tips).
3. The tool generates a draft backlog: user stories with acceptance criteria, open questions and detected contradictions.
4. For each story, the BA can see the source fragment it was derived from and verify it.
5. The BA accepts, edits or rejects each item. Open questions become a follow-up list for stakeholders.
6. Approved items are sent to Jira as an Epic with User Stories.
7. Edits and rejections are captured as feedback for improving the agent.
 
### 7.2 High-level flow
```mermaid
flowchart LR
  subgraph Inputs
    N[Notes]
    P[Presentation]
    T[Transcript]
    G[/Guidelines/]
  end

  N & P & T & G --> R[Requirement extraction]
  R --> S[User story generation with sources]
  S --> O[Output: user stories, open questions, contradictions]
  O --> H{BA review}

  H -->|accepted| J[(Jira)]
  H -->|edited| J
  H -->|edited / rejected| E[Evaluation & feedback]
  E -.->|improve prompts & guidelines| R
```
 
## 8. Functional Requirements (MVP)
 
| ID | Requirement | Priority | Notes |
|---|---|---|---|
| WtB-01 | Extract requirements and generate user stories with acceptance criteria; each story cites its source fragment | Must | Core value of the system |
| WtB-02 | Accept workshop notes and transcript as text input | Must | Without input data the agent has nothing to analyse |
| WtB-03 | Identify open questions and unresolved issues | Must | Directly addresses forgotten issues (Section 2) |
| WtB-04 | Use a fixed default story template and Definition of Ready | Must | Consistent output structure is required for evaluation |
| WtB-05 | Evaluate output quality on test data against a gold standard | Must | Validates the core hypothesis (Section 5.2) |
| WtB-06 | Record review status per item: accepted / edited / rejected | Must | Enables human verification and feedback (Section 6) |
| WtB-07 | Accept workshop presentation (PDF/PPTX) as input | Should | Adds context; text extraction from slides is a separate technical challenge |
| WtB-08 | Detect contradictions between sources | Should | Valuable, but the core hypothesis can be tested without it |
| WtB-09 | User-configurable guidelines | Should | Default template covers the MVP |
| WtB-10 | Review UI for accepting, editing and rejecting items | Should | Review can be done in a structured file in the MVP |
| WtB-11 | Send approved items to Jira as Epic + Stories | Should | Saves time for the user; not needed to validate quality |
| WtB-12 | Multi-language support | Won't (now) | Single language is sufficient to validate the hypothesis |
 
## 9. AI Behaviour & Guardrails
 
<!--
Sekcja, której brakuje w większości PRD. Tu pokazujesz myślenie AI PO.
-->
 
- **Human-in-the-loop:** the BA must verify every generated user story against the source fragments cited in the agent's output. Only after this review is an item processed further: accepted and edited items are sent to Jira, rejected items are returned for correction and recorded as feedback for evaluation. The agent cannot send anything to Jira on its own: the transfer is triggered by the system only for items with an approved status.
- **Traceability:** for every extracted requirement and user story, the agent indicates the source it was derived from: the document (notes, presentation or transcript) and the exact fragment. The BA verifies each item against this source information, which makes it possible to check quickly whether a requirement was actually discussed in the workshop or was invented by the agent.
- **Uncertainty handling:** the agent does not guess when information is missing or sources contradict each other. Instead, it:
  - lists all gaps and contradictions in a separate **Open questions & contradictions** section of the output, each with its source references;
  - flags the affected user stories as *incomplete*, so the BA can see which items need clarification before approval.

  Open questions are not treated as user stories: they represent clarification work with stakeholders, not user needs. In Jira they can be created as a separate task linked to the affected stories.
- **Failure modes:** the agent may hallucinate, i.e. generate requirements that were not discussed in the workshop. To prevent such errors from reaching the backlog, every output is reviewed by the BA. As the system's quality improves over time, the level of BA involvement can be gradually reduced, e.g. from reviewing every item to reviewing only flagged or low-confidence items. Any such change is driven by evaluation results: it is considered only once the quality metrics (Section 5.2) consistently meet their targets.
- **What the agent must never do:**
  - Write user stories to Jira without explicit BA approval. This is enforced by the system, not by instructions to the model: only items with an approved status can be sent.
  - Add requirements without a source reference.
  - Silently resolve contradictions or fill in missing information by guessing.
  - Modify or delete existing items in Jira.
  - Change user stories that the BA has already approved.

## 10. Non-Functional Requirements

 
- **Cost:** target ≤ $0.50 per workshop hour (all input materials, full pipeline), e.g. ≤ $1 for a 2-hour workshop and ≤ $7 for a two-day workshop. Actual token usage and cost are logged for every run.
- **Latency:** 1h
- **Privacy & data:**
  - **MVP scope:** the system is developed and evaluated exclusively on synthetic workshop materials. No real company, client or employee data is used.
  - **Personal data:** real workshop transcripts typically contain personal data (participant names, attributed statements). The agent does not need participant identities to extract requirements, so speaker names can be pseudonymised (e.g. "Participant A", "Product Manager") before processing.
  - **Third-party processing:** input materials are sent to an external LLM API. In a production setting this requires a data processing agreement with the provider, review of its data retention terms, and, where required, EU data residency.
  - **Business confidentiality:** workshop content is often subject to NDA. Use in a real project requires approval from the data owner (client or employer) before any materials are processed.
  - **Storage & secrets:** inputs and outputs are stored locally only for the duration of processing and review. API keys and Jira credentials are stored in environment variables and never committed to the repository.
- **Language:** english, polish, german
 
## 11. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| **Omission of implicit requirements:** the agent misses requirements that were mentioned only in passing or implied rather than stated directly | Medium | High | Measured by requirement coverage in evals (Section 5.2); test data includes deliberately implicit requirements; open questions section prompts the BA to check unclear topics |
| **Automation bias:** the BA starts trusting the output without checking sources, so errors reach the backlog despite the review step | Medium | High | Source fragment shown next to every story; stories flagged as incomplete require explicit review; acceptance rate monitored, since a sudden rise to near 100% may indicate superficial review |
| **Poor input quality:** transcripts contain recognition errors, missing speaker labels or fragmented sentences, reducing the quality of the analysis | High | Medium | Test data includes imperfect transcripts; agent flags unclear fragments as open questions instead of interpreting them; multiple sources (notes, presentation) used to cross-check |
 
## 12. Assumptions & Open Questions
 
### Assumptions

- Transcriptions from every workshop are available as text for BA.
- BA will always have time to verify user stories created by an agent.
- Knowledge base received from workshop will always contain up to date information about the process.
- Cost of ≤ $0.50 per workshop hour is achievable with the multi-step pipeline. 
 
### Open questions

**Agent & output**
- [ ] **Q-01:** Should rejected stories be regenerated by the agent based on BA comments, or only recorded as feedback? (Section 9)
- [ ] **Q-02:** What level of granularity should user stories have: one story per requirement, or grouped into larger stories under an epic?
- [ ] **Q-03:** How should the agent handle a requirement that is mentioned in several sources: one story with multiple source references, or separate items merged later?
- [ ] **Q-04:** How should the agent treat statements that are not requirements but decisions, assumptions or ideas raised during the workshop?

**Long workshops**
- [ ] **Q-05:** What is the optimal segment size for long workshops (agenda block, half-day, fixed token limit)? *To be answered by evals.*
- [ ] **Q-06:** If a topic changes between day 1 and day 2, which version should be treated as valid: the latest one, or should it always be flagged as a contradiction?

**Evaluation & quality**
- [ ] **Q-07:** Which model offers the best quality-to-cost ratio for this task? *To be answered by evals → ADR.*
- [ ] **Q-08:** How strictly should a story be matched to the gold standard: exact requirement match or semantically equivalent? *Affects coverage metric.*

**Review & Jira**
- [ ] **Q-09:** How should open questions be represented in Jira (separate task, comment, label)?
- [ ] **Q-10:** What happens to stories that the BA neither accepts nor rejects (e.g. postponed until stakeholder clarification)?
 
## 13. Milestones
 
| Stage | Scope | Exit criteria | Status |
|---|---|---|---|
| 0 | Product framing (PRD) | PRD approved | |
| 1 | Test dataset + gold standard | 10–15 transcripts, 3–5 gold outputs | |
| 2 | Agent pipeline | Structured, validated output with traceability | |
| 3 | Evaluation harness | Metrics from 5.2 computed automatically | |
| 4 | Human-in-the-loop UI | Review, edit, approve flow | |
| 5 | Jira integration | Approved items created as Epic + Stories | |
| 6 | Packaging | README, ADRs, demo video | |
 
 