# Research: sources/perfetto/ui/src/widgets/empty_state.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/empty_state.ts`
- Purpose: reusable empty/loading/placeholder widget.
- Key symbols: `EmptyStateAttrs`, default `icon = Icons.NoData`, optional `title`, and `fillHeight` class handling via `classNames`.
- Dependencies/integration: imports `Icon`, semantic icon constants, `HTMLAttrs`, and `empty_state.scss`.
- Risks/study: children are always wrapped in `.pf-empty-state__content`; callers needing multiline content may need custom CSS to override the SCSS defaults.
