# Research: sources/perfetto/ui/src/widgets/details_shell.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/details_shell.scss`
- Purpose: structural styling for details panels with sticky-ish header bar and scrollable content area.
- Key symbols/config: `.pf-details-shell`, `.pf-header-bar`, `.pf-header-title`, `.pf-header-description`, `.pf-header-buttons`, and `.pf-fill-height`.
- Dependencies/integration: used by `DetailsShell` in `details_shell.ts`.
- Risks/study: header/content sizing assumes a column flex container; overflow behavior changes when `pf-fill-height` is present.
