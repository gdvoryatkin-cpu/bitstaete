# Batch 7 review — Overlays

**Disposition: PARTIALLY ACCEPTED.** The report adds a usable family inventory for Dialog and ScreenOverlay and distinguishes demonstrated structure from untested interactions. This is a review of Claude's reported evidence. No independent Figma verification was performed for this review.

## Accepted registry updates

- Dialog has four listed variants. Desktop/Neutral is the only variant with inspected internal composition.
- ScreenOverlay has Dialog and Drawer presentations. The observed child IDs are adequate starting points for the source-variant check.
- The Dashboard sign-out and Allocation drawer example nodes were located. Presence of an example frame and the source chain inside it are separate evidence.

## Evidence corrections

- Keep `2085:23052 → 1172:2032` and `2085:23079 → 1909:9557` as INFERENCE until exact links are observed. Geometry and layer names cannot confirm a main variant.
- ScreenOverlay links from hidden layers remain INFERENCE. Classify `2619:49438` as a Transactions working-frame layer and tie any canonical-master claim to the inspected screen hierarchy.
- A demo example does not establish its library source variant, runtime usage, or prototype wiring. Toast was requested but absent from the usage trace. Scrim ownership and dismissal or focus behavior remain NOT TESTED.
- The report carries earlier open items forward, but still needs the remaining-library coverage list requested by the handoff.

## Acceptance for the follow-up

1. For each ScreenOverlay child, obtain the actual source variant and parent set or give the attempted read and mark the unresolved link NOT TESTED.
2. Trace the Dashboard Sign-out, Allocation drawer, and Toast examples using example, instance, variant, and set IDs where available. Record hidden slots separately and keep the Transactions working frame distinct.
3. Record scrim ownership if inspectable and list remaining library sections, with coverage limits where the page or section cannot be inspected. Preserve NOT TESTED for unavailable prototype reactions.

Use [the handoff](HANDOFF.md) for the active scope. Work in Figma read-only and preserve color-token values in every mode.

## Follow-up review — 2026-12-09

**Disposition remains PARTIALLY ACCEPTED.** Accept the reported allocation hover reactions and the TopBar identity navigation for the inspected examples. These data resolve part of the prototype wiring question. They do not establish that the standalone ClientSwitcher is unused or that all uses of Allocation share these reactions.

Record dialog and drawer open or dismiss as "no reaction found in scanned demo subtree." Keep behavior outside those subtrees NOT TESTED. Focus trapping, Escape, and scrim dismissal cannot be classified as code-only from these scans.

The requested exact source variants for `2085:23052` and `2085:23079`, Dashboard demo instance chains (including Toast), scrim ownership, and remaining library-section coverage still need evidence. This review assessed the reported results without a separate Figma scan.

## Structural follow-up review — 2026-12-09

**Disposition: accepted for the Batch 7 structural inventory.** Direct Figma source lookups confirmed both ScreenOverlay child variants, the three Dashboard demo chains, and the named Transactions and Holdings slots. The two ScreenOverlay roots own the scrim fill. The remaining-section list is included in the [report](batch-07.md).

Keep component-level open and dismiss reactions, focus behavior, and scrim-click behavior NOT TESTED. The earlier demo reaction coverage remains scoped to those examples. Advance the read-only inventory to Authentication.
