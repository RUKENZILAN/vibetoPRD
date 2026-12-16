# Vibe-to-PRD

**English** | [Türkçe](README.tr.md)

Turns a one-sentence product idea into a structured product document: discovery notes, PRD, user stories, technical architecture, risk analysis and a critical review.

![Vibe-to-PRD, English interface showing the example project](docs/screenshot-en.png)

*The screenshot shows the built-in example project, which was written by hand to demonstrate the format.*

## Why

A single "write me a PRD" prompt gives a long text that is hard to check. Vibe-to-PRD splits the work the way a product team does: each step has one role, a fixed output structure and only the context it depends on.

## Agent pipeline

```mermaid
flowchart LR
  I([Idea]) --> D[Discovery] --> P[PRD]
  P --> S[User stories]
  P --> A[Architecture]
  A --> R[Risks]
  S --> V[Reviewer]
  R --> V
```

| Agent | Output |
|---|---|
| Discovery | Problem, personas, north star metric, risky assumptions and how to test them |
| PRD | Goals, non-goals, success metrics, prioritised requirements, release plan |
| Stories | Epics, user stories, acceptance criteria, story points |
| Architecture | System layers, technology choices with alternatives, data model, AI evaluation and guardrails |
| Risks | Likelihood/impact matrix, mitigations, early warning signals, kill criteria |
| Reviewer | Scores, inconsistencies and gaps, next steps |

Story and architecture agents run in parallel.

## Features

- **Traceability:** requirements with no user story are flagged. This is computed in code, not by the model.
- **Section-level revision:** give an instruction such as "narrow the MVP scope"; sections that directly depend on it are marked out of date.
- **Resume:** stop a run or recover from an error, then run only the missing steps.
- **Export:** Markdown download, copy to clipboard, and a stories CSV for backlog tools.
- **Turkish and English:** one toggle for the interface, the example and new documents. Saved documents stay in the language they were generated in.
- **Private history:** each signed-in user's projects are stored in their own space.

## How it is built

A single HTML file with vanilla JavaScript and CSS, no build step. It runs as a [Claude](https://claude.ai) artifact and uses its runtime:

| Capability | Used for |
|---|---|
| `sample` | Model calls with structured JSON output, on the viewer's own Claude account |
| `db` + `user` | Per-user project history |
| `downloads` | Markdown and CSV files |

Design decisions:

- Each agent's reply is parsed as JSON and checked for its key list before it is accepted.
- Model output is HTML-escaped before rendering.
- The idea is passed to the model as data, with an instruction not to follow commands inside it.
- CSV cells that start like spreadsheet formulas are neutralised.

## Running it

Live generation needs the Claude artifact runtime. To run your own copy, give `index.html` to Claude and ask it to publish it as an artifact with the `sample`, `db`, `user` and `downloads` capabilities.

Opening `index.html` directly in a browser shows the interface and the example project only. Running it elsewhere would require replacing the `window.claude` calls with a backend of your own.

## Limitations

- Output is a first draft. Verify assumptions, estimates and legal risks before acting on them.
- There is no automated evaluation of output quality yet; the reviewer agent is itself a model.
- Each run uses the viewer's Claude usage allowance.

## Roadmap

- Standalone version with its own backend
- A fixed set of test ideas to measure output quality across prompt changes
- One-click application of reviewer suggestions

  <img width="2400" height="1800" alt="screenshot-en" src="https://github.com/user-attachments/assets/4bae0864-80ee-41aa-aaea-e772fe10a0f5" />

