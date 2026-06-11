# Research: sources/perfetto/ui/src/widgets/error.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/error.ts`
- Purpose: tiny helper for rendering error content.
- Key symbols: `renderError(children)` returning `m('.pf-error', children)`.
- Dependencies/integration: depends only on Mithril and `error.scss`.
- Risks/study: function form avoids component state/lifecycle entirely; callers supply all semantics/content.
