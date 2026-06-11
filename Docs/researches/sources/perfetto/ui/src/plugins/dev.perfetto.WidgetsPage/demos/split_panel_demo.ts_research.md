# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/split_panel_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/split_panel_demo.ts`
- Purpose: demo for `SplitPanel` across horizontal/vertical layouts, percent-vs-pixel sizing, and which side is controlled.
- Important symbols/config: module-level `splitValue`, `renderSplitPanel()`, `direction`, `split: {pixels}|{percent}`, `controlledPanel`, `minSize`, `onResize`.
- Dependencies/integration: `SplitPanel`, `EnumOption`, widget-showcase utilities.
- Risks/study notes: `splitValue` is global across demo instances/options, so state persists when toggles change. The `key` forces remount when layout mode changes.
