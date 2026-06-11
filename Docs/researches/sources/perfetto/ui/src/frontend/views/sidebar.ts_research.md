# Research: sources/perfetto/ui/src/frontend/views/sidebar.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/views/sidebar.ts`
- Purpose: renders the main navigation sidebar, section grouping, built-in trace/support actions, branding, version/footer badges, and visibility animation redraw management.
- Key symbols: `Sidebar`, `getCurrentTraceItems()`, `getConvertTraceItems()`, `getSupportGlobalItems()`, `getSupportTraceItems()`, `GITILES_URL`.
- Dependencies/integration: `AppImpl.sidebar.menuItems`, `SIDEBAR_SECTIONS`, action helpers (`shareTrace`, `downloadTrace`, conversions, metatrace), channel/version metadata, `Animation` + `raf`.
- Risks/study notes: section content is partially synthesized here rather than fully plugin-driven; built-ins mutate item arrays before rendering; animation redraw loop duration is hardcoded to match SCSS.
