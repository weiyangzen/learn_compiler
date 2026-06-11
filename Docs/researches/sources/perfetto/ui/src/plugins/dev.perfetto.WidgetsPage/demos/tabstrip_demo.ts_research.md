# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/tabstrip_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/tabstrip_demo.ts`
- Purpose: legacy demo for `TabStrip`, explicitly marked deprecated in favor of `Tabs`.
- Important symbols/config: module-level `currentTab`, `Callout` with `Intent.Warning`, `onTabChange`.
- Dependencies/integration: `TabStrip`, `Anchor`, `Callout`, showcase helpers.
- Risks/study notes: important as migration context only; the warning text documents the feature gap relative to `Tabs`.
