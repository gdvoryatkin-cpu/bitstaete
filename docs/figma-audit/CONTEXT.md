# BitStaete Figma audit context

The audit maps the BitStaete design-system library to the screens that use it. It should establish which abstractions are useful, where responsibility overlaps, how components compose, and which simplifications can preserve existing behavior. The Angular prototype is documented separately in [its handoff](../HANDOFF.md).

## Scope and constraints

- Figma source: BitStaete-App, Components page `817:2`. The observed library tiers are Elements, Patterns, and Product. Audit the component families, internal building blocks, and their consumers on product screens.
- The current stage is DS-AUDIT-01.1, a read-only inventory. Preserve color token values in every mode and defer any binding change that would alter the rendered colors.
- Cover web and mobile wherever masters or relevant states are available. Record page, screen master, library, and QA coverage explicitly.
- The audit records Figma structure and prototype evidence. Conclusions about the running application require separate evidence. This branch is public, so publish only shareable summaries and evidence. Keep original internal exports, private screenshots, client data, and credentials in their existing private locations.

## Evidence carried into the current batch

| Area            | Established in prior passes                                                                                                                                                                                                                                  | Open questions                                                                                                       |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| Transactions    | The web master uses PanelTransactions → TransactionsTable → TableRow. Desktop Empty and No results use EmptyState. Mobile Empty uses EmptyState and Tabs. Loading uses Skeleton in local table-shaped layout.                                                | Other mobile states, the exact Error main, and the desktop Tabs consumers still need evidence.                       |
| Allocation      | Dashboard uses PanelAllocation Desktop Compact/Bar, with a locally assembled bar of StackSegment instances and TableRow Allocation. The checked Detailed/Bar library variant uses AllocationStack. The reviewed Hover=1 variant contains a Tooltip instance. | Detailed consumers and prototype transitions remain open. A parent-level hover may coordinate more than one child.   |
| Holdings        | The web master uses HoldingsSection and HoldingsTable. The two checked HoldingsTable layouts reference the Holdings row variant.                                                                                                                             | Other PanelPositions usages and the purpose of the alternative panel remain open.                                    |
| Table cells     | TableCell has 20 variants. Some TableRow views use it alongside local cells, while the checked Transactions detailed view uses local cells.                                                                                                                  | A common cell contract needs proof across content, sizing, bindings, and overrides before a migration is considered. |
| Recent activity | The checked Dashboard instances with Dutch layer names point to PanelRecentTransactions. Examined local frames contain shared Skeleton or EmptyState.                                                                                                        | The origin of local frames and any prototype behavior remain open.                                                   |
| Navigation      | The Dashboard web master has confirmed NavRail and TopBar variants. TabBar and Tabs have different documented roles, and Tabs is confirmed in the mobile transaction Empty variant.                                                                          | Exact variants on the other web masters, mobile consumers, and reactions are only partially covered.                 |

Earlier reports contain candidate issues in Elements such as duplicated-looking tokens, inconsistent variant vocabularies, and focus representation. Treat those as leads until actual bindings, semantics, states, or product behavior are verified. Shared values and similar visuals alone are insufficient evidence for consolidation.

## Current scope

Batches 1–6 cover transactions and tables, parts of Portfolio panels and Structure & metrics, Navigation, and Feedback & loading. This is partial library coverage. [HANDOFF.md](HANDOFF.md) defines the current Batch 7 work and [WORKFLOW.md](WORKFLOW.md) defines the review criteria and stages.
