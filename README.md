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

## Design principles

TrueMargin is organized around workflow execution rather than dashboarding alone. The core unit is the weekly operating and finance loop:

- detect the leak before close
- explain it
- request context
- recommend a bounded action
- keep humans in the approval loop
- learn from what was accepted or rejected

This keeps the product operationally useful while maintaining clear approval boundaries for finance-related actions.

## Repository scope

This repository is a public case-study version of the project. It documents the product architecture, workflow design, and system model without publishing sensitive partner context or internal development history.
