# Batch 7 — Overlays

Source: Claude's read-only Figma inventory, supplied in chat and transcribed here. Statuses reflect the strength of the reported evidence. See [the review](batch-07-review.md) for acceptance and follow-up.

Scope: Overlays section `1768:8498` (Dialog `1172:2111`, ScreenOverlay `2085:23139`) with a cross-reference to Drawer `1909:9573`. Claude reported that no Figma edits or color changes were made.

## Component families

| Family | Variants | Inspected composition |
| --- | --- | --- |
| Dialog `1172:2111` | Desktop/Neutral `1172:2003`, Desktop/Destructive `1172:2032`, Mobile/Neutral `1172:2059`, Mobile/Destructive `1172:2085` | Desktop/Neutral contains a local leading icon disc `1172:2005`, close control `1172:2009`, title and body, cancel `1172:2020`, and confirm `1172:2024`. Claude reported IconButton `821:82` and Button `1183:2554` as the corresponding families. Exact source variant IDs for the three controls were not supplied. |
| ScreenOverlay `2085:23139` | Presentation=Dialog `2085:23051`, Presentation=Drawer `2085:23078` | The two variants contain surface instances `2085:23052` and `2085:23079`, respectively. Scrim ownership remains NOT TESTED. |

## Instances and usage

| Context | Observed node | Reported target or evidence |
| --- | --- | --- |
| ScreenOverlay Dialog presentation | Child `2085:23052` | Dialog family reported. Desktop/Destructive `1172:2032` is INFERENCE based on height. |
| ScreenOverlay Drawer presentation | Child `2085:23079` | Allocation `1909:9557` in Drawer set `1909:9573` is INFERENCE based on name and width. |
| Transactions and Holdings | Hidden Overlay layers `2378:655`, `2619:49438`, `2336:2368` | ScreenOverlay is INFERENCE based on name and geometry. The `2619:49438` layer belongs to the Transactions working frame, as recorded in the earlier batches. |
| Dashboard demo section `2085:24423` | Sign-out example `2085:24424` and Allocation drawer example `2085:25608` | Example frames were found. Exact nested instance, source variant, and set chains were not supplied. |
| Dashboard toast | No trace provided | NOT TESTED for this batch. |
| Drawer Navigation `1135:1676` | No confirmed usage reported | INVESTIGATE within the stated search scope. |

## Coverage

Claude listed all four Dialog variants, inspected the Desktop/Neutral composition, and reported the immediate contents of both ScreenOverlay presentations. Other Dialog internals, scrim ownership, hidden-slot source variants, exact demo usage chains, prototype reactions, and the Account, Auth, and QA pages were not verified. Runtime behaviors described in component documentation, including focus trapping, Escape, scrim click, and focus return, are NOT TESTED. A library-wide list of remaining sections was not delivered.

Carry forward the open checks for PanelPositions, PanelChart, PanelHoldings, Spinner, Notice, Drawer Navigation, and ClientSwitcher. TableCell's description says 16 variants while the prior inventory counted 20.

## Follow-up on prototype reactions — 2026-12-09

Source: Claude's reported Figma interaction-overview scans. This pass examined two Dashboard examples. Direct scans of the Dialog and ScreenOverlay component subtrees could not complete because the interaction tool became unavailable.

| Scope | Reported evidence | Status |
| --- | --- | --- |
| Sign-out dialog example `2085:24424` | 17 reactions in the scanned subtree. No dialog open, cancel, confirm, or dismiss reaction observed. | No matching reaction found in this scan. Component-level and runtime behavior remain NOT TESTED. |
| Allocation drawer example `2085:25608` | 31 reactions in the scanned subtree. The drawer is depicted open. No drawer open, dismiss, or scrim reaction observed. | No matching reaction found in this scan. Component-level behavior remains NOT TESTED. |
| Allocation content in the scanned examples | Segment and row hit areas use `ON_HOVER → CHANGE_TO` to target parent Hover variants. Reported targets include `2658:15284`, `2658:15531`, `2658:15763`, and `2658:15996`. The reported source suffix `2674:16045` targets `2658:15284`; the donut source suffix `2661:13490` targets `2657:10335`. | CONFIRMED for the reported reactions and inspected scope. |
| TopBar identity | The nested identity layer ending in `2076:12719;1273:3207` carries `ON_CLICK → NAVIGATE_TO 1864:10335`. | CONFIRMED for this trigger. Usage of the standalone ClientSwitcher `962:389` remains NOT TESTED. |

Coverage remains open for component-subtree reactions, other potential triggers, focus and scrim behavior, exact ScreenOverlay child source variants, the Dashboard Toast trace, scrim ownership, and the remaining library-section inventory. Account, Auth, and QA pages were outside this follow-up.

## Direct structural verification — 2026-12-09

The Figma Plugin API returned the following exact instance-to-source links. These supersede the earlier geometry and name inferences.

| Instance or context | Source variant | Component set |
| --- | --- | --- |
| ScreenOverlay child `2085:23052` and nested Sign-out dialog `I2085:24424;2085:24342;2085:23052` | Dialog Desktop/Destructive `1172:2032` | `1172:2111` |
| ScreenOverlay child `2085:23079` and nested Allocation drawer `I2085:25608;2085:24342;2085:23079` | Drawer Allocation `1909:9557` | `1909:9573` |
| Sign-out demo overlay `I2085:24424;2085:24342` | ScreenOverlay Dialog `2085:23051` | `2085:23139` |
| Allocation drawer demo overlay `I2085:25608;2085:24342` | ScreenOverlay Drawer `2085:23078` | `2085:23139` |
| Success toast demo `2085:25031`, visible toast `I2085:25031;2085:24306` | Toast Desktop/Success `1169:1980` | `1169:2064` |
| Overlay slots `2378:655` (Transactions master), `2336:2368` (Holdings master), and `2619:49438` (Transactions working frame) | ScreenOverlay Dialog `2085:23051` | `2085:23139` |

All three Dashboard demos are instances of the standalone Dashboard web master `1523:4355`. Both ScreenOverlay presentation variants own the scrim as a solid fill on the root component, with 60% paint opacity and binding `VariableID:799:12`. The Dialog and Drawer surfaces are child instances. This check concerns structure and does not establish scrim-click or dismissal behavior.

### Remaining library coverage

The Components page section list was verified through the second level. Product Authentication `1278:3206`, Flow kit `1758:8073`, and Account panels · Wireframe `2602:10170` have no systematic coverage in the recorded batches. Chart anatomy `1758:8072` and Allocation `1768:8441` have partial dependency evidence. Elements, Lists & filtering, Tables & pagination, Structure & metrics, Portfolio panels, Navigation, and Feedback & loading have partial inventory or usage coverage. Reviews & contracts and Keyboard references were identified as separate reference sections. Prototype checks that were outside the earlier demo scans remain NOT TESTED.
