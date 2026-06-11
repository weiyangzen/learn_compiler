# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/button_group_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/button_group_demo.ts`
- Purpose: shows `ButtonGroup` both for grouped actions (`Commit` + context menu icon) and radio-style active-state selection.
- Important symbols/config: local `RadioButtonGroupDemo()` closure keeps `setting: 'yes' | 'maybe' | 'no'`; `renderButtonGroupDemo()` exposes `variant`, `disabled`, `intent`.
- Dependencies/integration: combines `Button`, `ButtonGroup`, `Stack`, `Anchor`, `CodeSnippet`, and `Intent`.
- Risks/study notes: selection state is internal to the demo closure and not externally controlled; useful for studying grouped-border rendering and active button semantics.
