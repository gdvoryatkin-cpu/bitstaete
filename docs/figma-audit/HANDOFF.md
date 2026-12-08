# BitStaete Figma audit handoff

Start here for the active assignment. See [project context](CONTEXT.md), [audit workflow and plan](WORKFLOW.md), and the [original prompts](PROMPTS.md).

## Current task: Batch 7 — Overlays

Status: ready for Claude Code. This is part of the DS-AUDIT-01.1 inventory.

Work in read-only mode in Figma. Preserve existing color token values in every mode. This task covers audit documentation only.

1. Inventory the Dialog and ScreenOverlay families in the Overlays section. Record the variants and properties examined, direct dependencies, and ownership of the backdrop, content, actions, and dismiss controls.
2. Trace the Dashboard modal, toast, and Allocation drawer examples to their main components. For each confirmed usage, record the example or screen ID, instance ID, main variant ID, and component set ID where applicable. Identify screen masters, hidden slots, and demos separately.
3. Record what the layer tree establishes and what prototype reactions establish. Mark opening, closing, and transitions as NOT TESTED when reaction data is unavailable.
4. List remaining library sections and unresolved checks. Carry forward any previously open component-usage question if this pass provides new evidence.

## Handoff workflow

- Claude Code writes the Batch 7 report to `docs/figma-audit/batch-07.md` and records the exact Figma nodes checked, findings, and coverage.
- Codex reviews the report in `docs/figma-audit/batch-07-review.md` and updates the next task in this handoff.
- Use the `figma-audit` branch for this exchange. Keep the Angular prototype handoff in `docs/HANDOFF.md`.
- This repository is public. Keep internal audit exports, client data, and credentials out of committed files.
