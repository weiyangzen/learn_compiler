# Research: sources/perfetto/ui/src/widgets/tab_strip.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/tab_strip.ts`
- Purpose: deprecated simple controlled tab-strip component.
- Key symbols: `TabOption` and `TabStripAttrs`; `onTabChange` is mandatory and active tab is fully controlled via `currentTabKey`.
- Dependencies/integration: only depends on `Icon`; inline helper renders either string icons or arbitrary children.
- Risks/study notes: no content rendering, close buttons, menus, rename, or reorder support; kept for compatibility while callers migrate to `Tabs`.
