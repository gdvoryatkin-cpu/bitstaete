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
