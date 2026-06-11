# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/combobox_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/combobox_demo.ts`
- Purpose: demonstrates `Combobox` fuzzy suggestion filtering with optional leading icon and per-item icons.
- Important symbols/config: module-level `SAMPLE_SUGGESTIONS`, module-level mutable `selectedValue`, `renderCombobox()`, `onChange`, `suggestions` accepting either strings or `{value, icon}` objects.
- Dependencies/integration: uses `Combobox` and widget-showcase utilities.
- Risks/study notes: `selectedValue` is shared across renders/page lifetime, so showcase state persists globally rather than per-instance; good example of the widget’s non-binding suggestion model.
