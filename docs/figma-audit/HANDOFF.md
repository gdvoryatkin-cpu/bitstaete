# BitStaete Figma audit handoff

Start here for the active assignment. See [project context](CONTEXT.md), [audit workflow and plan](WORKFLOW.md), and the [original prompts](PROMPTS.md).

## Current task: Batch 8 — Authentication

Batch 7 structural inventory is accepted. See the [report](batch-07.md) and [review](batch-07-review.md) for the exact overlay chains and remaining prototype checks.

1. Inventory component families in Product → Authentication (`1278:3206`). Record role, available variants and properties, and confirmed direct instance dependencies.
2. Trace the available canonical web and mobile authentication screen masters to their forms and shared inputs, feedback, and actions. Record instance ID, actual source variant ID, and component set ID where applicable. Record flow illustrations and QA examples separately from canonical masters.
3. Record any directly observed dependencies on Flow kit (`1758:8073`). Leave a systematic Flow kit inventory for a later pass. Report which pages, forms, and states were checked and mark gaps NOT TESTED.
4. Write the evidence and coverage to `docs/figma-audit/batch-08.md` on this branch.

Work in read-only mode in Figma and preserve existing color-token values in every mode.

## Handoff workflow

- The audit report records the exact Figma nodes checked, findings, and coverage. Codex records acceptance and follow-up in the corresponding review file.
- Use the `figma-audit` branch for this exchange. Keep the Angular prototype handoff in `docs/HANDOFF.md`.
- This repository is public. Keep internal audit exports, client data, and credentials out of committed files.
