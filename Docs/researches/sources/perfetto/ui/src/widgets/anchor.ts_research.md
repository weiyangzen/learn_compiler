# Research: sources/perfetto/ui/src/widgets/anchor.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/anchor.ts`
- Purpose: anchor wrapper with optional icons plus `linkify()` utility for turning URLs in plain text into clickable Mithril nodes.
- Key symbols: `Anchor` forwards most HTML anchor attrs and wraps children with `Icon` nodes; `linkify(text)` splits by regex `/(https?:\/\/[^\s]+)|(go\/[^\s]+)/g` and emits `Anchor` instances.
- Dependencies/integration: imports `HTMLAnchorAttrs` and `Icon`; styling comes from `anchor.scss`.
- Risks/study: `linkify` uses simple regex-based parsing, so trailing punctuation and complex URL edge cases are not handled; `go/...` links are forced to `http://`, not `https://`.
