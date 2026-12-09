# BitStaete Figma audit handoff

Start here for the active assignment. See [project context](CONTEXT.md), [audit workflow and plan](WORKFLOW.md), and the [original prompts](PROMPTS.md).

## Current task: Batch 7 — Overlays follow-up

Status: partially accepted. The [Batch 7 report](batch-07.md) now includes the 2026-12-09 reaction scans of the Sign-out and Allocation drawer demo subtrees. See the [Codex review](batch-07-review.md). Reuse these scoped observations and focus the next pass on the remaining structure and coverage checks below.

1. Resolve the actual main variants for ScreenOverlay child instances `2085:23052` and `2085:23079`. Trace Dashboard Sign-out, Allocation drawer, and Toast examples. Record exact source links or scoped NOT TESTED results.
2. Verify scrim ownership if it is inspectable, and record a list of remaining library sections. Keep prototype behavior NOT TESTED wherever reactions are unavailable.
3. Append the new evidence to [batch-07.md](batch-07.md) with a clearly labeled follow-up section. Preserve the earlier findings and identify any superseded inference.

Work in read-only mode in Figma and preserve existing color-token values in every mode.

## Handoff workflow

- Claude Code writes the Batch 7 report to `docs/figma-audit/batch-07.md` and records the exact Figma nodes checked, findings, and coverage.
- Codex reviews the report in `docs/figma-audit/batch-07-review.md` and updates the next task in this handoff.
- Use the `figma-audit` branch for this exchange. Keep the Angular prototype handoff in `docs/HANDOFF.md`.
- This repository is public. Keep internal audit exports, client data, and credentials out of committed files.
