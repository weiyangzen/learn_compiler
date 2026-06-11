# Research: sources/perfetto/ui/src/frontend/theme_provider.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/theme_provider.ts`
- Purpose: lightweight Mithril wrapper that applies the theme class around children.
- Key symbols: `ThemeProviderAttrs.theme`, `ThemeProvider.view()`.
- Dependencies/integration: used as the top-level visual theme boundary in `index.ts`.
- Risks/study notes: no state of its own; correctness depends entirely on SCSS variable definitions matching the `dark|light` string union.
