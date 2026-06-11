# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/middle_ellipsis_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/middle_ellipsis_demo.ts`
- Purpose: demo for truncating long text with center ellipsis.
- Important symbols/config: `renderMiddleEllipsis()`, width controlled by `squeeze`.
- Dependencies/integration: uses `MiddleEllipsis` and shared showcase tooling.
- Risks/study notes: useful for layout testing because the same text is rendered under narrow vs wide container widths.
