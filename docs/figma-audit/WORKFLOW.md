# Audit workflow and plan

Start with [HANDOFF.md](HANDOFF.md). Read [CONTEXT.md](CONTEXT.md) once for scope and baseline evidence. Open the relevant entry in [PROMPTS.md](PROMPTS.md) when starting a stage or a targeted follow-up.

## Roles and exchange

1. Codex writes the active assignment, scope, evidence requirements, and acceptance criteria in HANDOFF.md. Claude Code performs the audit and writes its report to the path named there.
2. Codex reviews the report in the corresponding review file, records remaining checks, and updates HANDOFF.md when the next task is selected.
3. The project owner approves any implementation or Figma edit. The inventory, architecture review, and migration planning are read-only. Use the dedicated `figma-audit` branch and preserve the separate Angular handoff.
4. Each pass should add new evidence or correct earlier entries. Keep existing evidence traceable and avoid copying whole reports into the current handoff. If access or coverage is limited, record the gap and move on to a scoped follow-up.

## Stages and deliverables

| Stage                                | Deliverable                                                                                                | Prompt                                |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| Inventory                            | Family and variant register, direct and reverse dependencies, screen usage, coverage and omissions         | DS-AUDIT-01 and DS-AUDIT-01.1         |
| System architecture review           | Findings about responsibility, abstraction, composition, duplication, state ownership, and variant economy | DS-AUDIT-02                           |
| Targeted component and screen checks | Deep evidence for selected families and for product screen composition and library coverage                | DS-AUDIT-03 and DS-AUDIT-04           |
| Target architecture and migration    | Proposed change sequence, affected consumers, dependencies, fallback, and acceptance criteria              | DS-REFACTOR-01                        |
| Implementation                       | Small approved changes with baseline and retest scope recorded                                             | Owner approval for each planned scope |
| Regression                           | Variant and screen comparisons, override and binding preservation, and verified prototype behavior         | DS-QA-01                              |

## Evidence and acceptance

- Use stable Figma IDs. Keep the instance ID, actual main variant ID, and component set ID separate. Distinguish families from variants, direct from transitive links, and library consumers from screen consumers.
- Record canonical masters, local frames, hidden slots, QA examples, and desktop/mobile scope separately. A local frame does not establish how it was created. A component present in a variant does not establish its trigger.
- Mark verified observations as CONFIRMED, plausible mappings as INFERENCE, missing coverage as NOT TESTED, and unresolved architecture questions as INVESTIGATE. Give the search scope before drawing any usage conclusion.
- Connect each recommendation to an observation, the product or maintenance consequence, technical feasibility, migration risk, and affected consumers. Review horizontal impact across families and screens.
- Report the checked, partially checked, and unchecked scope. Stage acceptance requires an evidence-backed account of the agreed scope and an explicit list of follow-ups.

## Architecture checks

| Area                | Checks                                                                                       |
| ------------------- | -------------------------------------------------------------------------------------------- |
| Abstraction         | ARCH-01 necessity, ARCH-02 missing abstractions, ARCH-03 duplication, ARCH-04 responsibility |
| Composition         | ARCH-05 composition, ARCH-06 nesting, ARCH-07 dependencies                                   |
| Component API       | ARCH-08 variant economy, ARCH-09 state ownership, ARCH-10 public properties                  |
| Resizing and growth | ARCH-11 layout, ARCH-12 responsiveness, ARCH-13 scalability                                  |
| Change impact       | ARCH-14 overrides, ARCH-15 tokens and styles, ARCH-16 screen composition, ARCH-17 coverage   |
| Long-term use       | ARCH-18 discoverability, ARCH-19 prototype behavior, ARCH-20 maintainability                 |

Before proposing a component, look for a demonstrated responsibility or useful encapsulation, compare existing components and a plain frame, and decide whether the surface warrants a public API. Before proposing a merge, verify equivalent roles and compatible behavior. Before recommending fewer variants, verify where state belongs and what a migration could break.
