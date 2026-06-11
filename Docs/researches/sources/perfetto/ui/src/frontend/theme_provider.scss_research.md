# Research: sources/perfetto/ui/src/frontend/theme_provider.scss

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/theme_provider.scss`
- Purpose: defines root theme CSS variables for light/dark modes and app-wide inherited colors/background/scrollbar styling.
- Key symbols/config: `.pf-theme-provider--light`, `.pf-theme-provider--dark`, numerous `--pf-*` palette tokens, sidebar-specific tokens, chart palette tokens, optional `--pf-img-filter`.
- Dependencies/integration: consumed by virtually all frontend SCSS via CSS variables; mounted by `ThemeProvider`.
- Risks/study notes: `display: contents` means no box generation; theme switching relies on remount/key changes from `index.ts`.
