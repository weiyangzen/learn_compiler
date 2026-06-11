# Research: sources/perfetto/ui/src/frontend/side_panel.scss

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/side_panel.scss`
- Purpose: styling for the right-side split panel/tab container.
- Key symbols/config: `.pf-side-panel`, `.pf-side-panel__tabs`, `.pf-tabs__content { overflow: auto; }`.
- Dependencies/integration: expects `Tabs` widget DOM structure and CSS variables from the theme.
- Risks/study notes: minimal rules; scroll behavior depends on nested tab content sizing.
