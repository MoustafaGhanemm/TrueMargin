# TrueMargin

TrueMargin is a pre-close margin intelligence product for multi-location operators.

The idea is simple: operators usually discover margin leakage after the books close, when it is already too late to fix the underlying week. TrueMargin is designed to catch those leaks earlier, explain them with source-backed evidence, ask for missing context, and prepare approval-ready actions before close.

## What problem it solves

Restaurants and similar operators often have financial signal spread across:

- POS exports
- invoices
- inventory counts
- labor reports
- accounting exports
- manager notes

The hard part is not storing the data. The hard part is running the weekly controller workflow across those systems quickly enough to act before close.

TrueMargin is built around that workflow.

## Product loop

1. Ingest operating and finance signals.
2. Normalize the data into shared entities.
3. Forecast likely margin leakage before close.
4. Show source-backed evidence for each finding.
5. Ask targeted context questions instead of guessing.
6. Recommend deterministic actions with tradeoffs.
7. Store approvals and outcomes as customer memory for the next run.

## Example outputs

- weekly owner memo
- manager follow-up list
- bookkeeper packet
- approval queue
- unresolved context list

## Architecture

```mermaid
flowchart LR
  A["Source files and operational signals"] --> B["Normalization layer"]
  B --> C["Margin model"]
  C --> D["Leak hypothesis engine"]
  D --> E["Evidence and explanation layer"]
  E --> F["Context request queue"]
  F --> G["Deterministic action engine"]
  G --> H["Approval decisions"]
  H --> I["Owner and bookkeeper artifacts"]
  H --> J["Customer memory"]
  J --> C
  J --> G
```

## Technical direction

The working implementation and design artifacts were structured around:

- Next.js for product surfaces
- TypeScript for domain modeling
- Postgres for durable workflow state
- AI-assisted explanation drafting layered on top of structured evidence
- deterministic rule-based actions for approval-gated financial workflows

## Why this project matters

What I like about TrueMargin is that it is not "AI over spreadsheets." The product thesis is that the useful unit is the workflow:

- detect the leak before close
- explain it
- request context
- recommend a bounded action
- keep humans in the approval loop
- learn from what was accepted or rejected

That makes it much more operational than a dashboard and much safer than pretending finance actions should be autonomous.

## Public repo note

This public repo is intentionally a case-study style version. It documents the product architecture, workflow design, and system thinking without publishing sensitive partner context or private development history.

## What I would emphasize in interviews

- Designed the system around decision workflows rather than generic analytics.
- Separated deterministic financial logic from LLM-generated narrative.
- Treated source traceability and approval boundaries as first-class product requirements.
- Focused on explainability, auditability, and human-in-the-loop control.
