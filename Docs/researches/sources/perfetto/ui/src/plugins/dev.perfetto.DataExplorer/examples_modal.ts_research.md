# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/examples_modal.ts

Source group: `group-007589-2b830e17d687`
Grouped report: `Docs/researches/groups/group-007589-2b830e17d687_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/examples_modal.ts`
- Purpose: modal dialog that displays clickable cards for built-in example graphs and resolves a promise with the selected example.
- Important symbols: exported `showExamplesModal`; internal `handleExampleClick`.
- Dependencies: Mithril, modal helpers `showModal`/`closeModal`, data from `EXAMPLE_GRAPHS`, and UI widgets `Card` and `Icon`.
- Integration role: thin UI wrapper around the static examples manifest. It presents example selection as an async promise, making it easy for callers to await user choice.
- Risks: both card click and modal close resolve the same promise path; correctness depends on modal framework behavior not triggering duplicate resolution side effects. Accessibility support exists (`role`, `tabindex`, keyboard handlers), but focus management is delegated to the modal system.
- Study notes: useful pattern example for promise-based modal selection in this codebase.
