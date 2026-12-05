# Workshop-to-Backlog Agent

An AI agent that turns workshop materials (notes, presentation and meeting transcript) into a reviewable draft backlog: user stories with acceptance criteria, open questions and detected contradictions. Every item is traced back to the source fragment it came from.

> **Status:** Early development. Product framing (PRD) is approved. Implementation has not started yet.

---

## Why

After a long workshop, a Business Analyst has to combine three sources (their own notes, the workshop presentation and the transcript) into a coherent set of requirements. This is slow, manual work. Worse, when a discussion branches into many threads, some topics are raised but never make it into the backlog. These gaps usually surface during implementation or testing, when they are much more expensive to fix.

Workshop-to-Backlog speeds up the synthesis step and makes forgotten topics visible. The BA stays in control and reviews every item.

## How it works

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

1. The BA uploads the workshop notes, presentation and transcript.
2. The BA selects or adjusts the guidelines (story template, Definition of Ready, project context).
3. The agent generates a draft backlog: user stories with acceptance criteria, open questions and contradictions.
4. Each story shows the source fragment it was derived from.
5. The BA accepts, edits or rejects each item. Open questions become a follow-up list for stakeholders.
6. Approved items are sent to Jira as an Epic with User Stories.
7. Edits and rejections are recorded as feedback to improve the agent.

## Who it is for

- **Business Analyst (primary user):** consolidates workshop output and owns the final backlog.
- **Product Owner:** gets a prioritisable set of stories and a list of questions for stakeholders.
- **Tech Lead:** sees scope, dependencies and risks earlier.
- **Developers:** work with requirements traceable to the original discussion.

## MVP scope

| ID | Requirement | Priority |
|---|---|---|
| WtB-01 | Extract requirements and generate user stories with acceptance criteria, each citing its source | Must |
| WtB-02 | Accept workshop notes and transcript as text input | Must |
| WtB-03 | Identify open questions and unresolved issues | Must |
| WtB-04 | Use a fixed default story template and Definition of Ready | Must |
| WtB-05 | Evaluate output quality against a gold standard | Must |
| WtB-06 | Record review status per item (accepted / edited / rejected) | Must |
| WtB-07 | Accept presentations (PDF/PPTX) as input | Should |
| WtB-08 | Detect contradictions between sources | Should |
| WtB-09 | User-configurable guidelines | Should |
| WtB-10 | Review UI for accepting, editing and rejecting items | Should |
| WtB-11 | Send approved items to Jira as Epic + Stories | Should |

**Out of scope:** audio transcription (the tool works on existing text transcripts) and writing to Jira without human approval.

## Guardrails

- **Human in the loop:** nothing reaches Jira without explicit BA approval. This is enforced by the system, not by instructions to the model.
- **Traceability:** every requirement and story cites its source document and the exact fragment.
- **No guessing:** missing information and contradictions are listed under *Open questions & contradictions*, and affected stories are flagged as *incomplete*.
- **Read-only towards existing work:** the agent never modifies or deletes existing Jira items or stories the BA has already approved.

## Measuring quality

The agent is evaluated on synthetic test transcripts against a hand-written gold standard.

| Metric | Target |
|---|---|
| Requirement coverage | ≥ 85% |
| Open-question recall | ≥ 80% |
| Contradiction detection | ≥ 70% |
| Stories accepted with no or minor edits | ≥ 80% |
| Time to a reviewed requirements list | 80% less than the manual process |

Full definitions and measurement methods are in the [PRD](docs/PRD.md#5-goals--success-metrics).

## Data and privacy

- The MVP uses **synthetic workshop materials only**. No real company, client or employee data.
- Inputs are sent to an external LLM API. Using real data requires approval from the data owner and an appropriate data processing agreement.
- API keys and Jira credentials are kept in environment variables and **must never be committed** to the repository.

## Roadmap

| Stage | Scope | Exit criteria |
|---|---|---|
| 0 | Product framing | PRD approved ✅ |
| 1 | Test dataset + gold standard | 10–15 transcripts, 3–5 gold outputs |
| 2 | Agent pipeline | Structured, validated output with traceability |
| 3 | Evaluation harness | Quality metrics computed automatically |
| 4 | Human-in-the-loop UI | Review, edit, approve flow |
| 5 | Jira integration | Approved items created as Epic + Stories |
| 6 | Packaging | README, ADRs, demo video |

## Getting started

_Setup instructions will be added once the agent pipeline (Stage 2) is in place._

## Documentation

- [Product Requirements Document](docs/PRD.md)

## Author

Olga Lachowska
