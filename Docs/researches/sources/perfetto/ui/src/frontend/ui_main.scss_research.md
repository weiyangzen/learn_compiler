# Research: sources/perfetto/ui/src/frontend/ui_main.scss

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/ui_main.scss`
- Purpose: grid layout shell for sidebar, topbar, loading bar, alerts, page content, and status bar.
- Key symbols/config: `.pf-ui-main` grid template areas/rows/columns, `__loading`, `__page-container`.
- Dependencies/integration: matches `UiMain` child order and CSS variable theming.
- Risks/study notes: `overflow: hidden` at root and `overflow: auto` on page container mean scroll ownership is centralized.
