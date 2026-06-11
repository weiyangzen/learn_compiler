# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/checkbox_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/checkbox_demo.ts`
- Purpose: demo for `Checkbox` in checkbox or switch variant, with label positioning, disabled state, and inline-text embedding.
- Important symbols/config: `renderCheckbox()`, `variant` enum (`checkbox`/`switch`), `label`, `labelLeft`, `showInlineText`.
- Dependencies/integration: uses `Checkbox` and the showcase helper.
- Risks/study notes: label and `labelLeft` are mutually demonstrated but not prevented from both being set by the harness.
