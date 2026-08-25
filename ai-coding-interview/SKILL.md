---
name: ai-coding-interview
description: "Complete AI coding interview/take-home projects from a README spec with minimal architecture, small modules, and continuous testing against hidden judge cases."
---

# AI Coding Interview

Treat the README as the only specification source. Read and restate requirements before coding.

## 1. Spec Review

- List hard requirements, forbidden choices, deliverables, run commands, and scoring points; separate must-haves from stretch goals.
- Keep exact field, enum, status, endpoint, and naming from the README; do not invent replacements.

## Type Notes

Read a note only when the task clearly matches that type; otherwise skip this section. Never read all notes.

- Backend/API tasks: read [references/backend-api.md](references/backend-api.md).
- TUI/CLI tasks: read [references/tui-cli.md](references/tui-cli.md).
- Data/pipeline tasks: read [references/data-pipeline.md](references/data-pipeline.md).

## 2. Tech Choice and Modules

- Choose the simplest stack the README allows that you know well; otherwise use the standard library or one lightweight framework.
- Split work into 4-8 small modules around the README's minimal closed loop: entry point, core logic, persistence/output; keep TUI/CLI state machines separate from rendering. Adjust the count to the task rather than forcing a fixed template.
- Define data models, interfaces, and state transitions before implementing.

## 3. Implement Module by Module

- Implement one verifiable module at a time; get the happy path working first, then exceptions and edge cases.
- Avoid extra dependencies, architecture, or refactors; choose the smallest interpretation that does not conflict with the README.

## 4. Test Continuously

- Run tests after every module or fix; do not defer testing to the end.
- Cover the happy path, key failures, boundaries, duplicates/concurrency/idempotency, invalid state transitions, and persistence after restart.
- On failure, reproduce and diagnose first, then make one targeted fix; avoid broad refactoring.

## 5. Delivery Check

- Run smoke tests exactly as the README says: app starts, sample works, process exits cleanly.
- Check every deliverable and required behavior against the spec; list unimplemented items and known limitations.
- Fix mismatches in commands, ports, formats, or naming before submitting.

## General

- Hidden cases often check field names, output order, lifecycle, state machines, cross-module behavior, idempotency, and boundaries; follow the README literally.
- Tasks may be backend API, TUI, CLI, or data projects; follow the README's minimal closed loop rather than a fixed template.
- When time is short, finish the main path and core state transitions before optional features.
