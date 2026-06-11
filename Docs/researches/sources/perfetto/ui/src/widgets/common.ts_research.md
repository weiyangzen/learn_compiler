# Research: sources/perfetto/ui/src/widgets/common.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/common.ts`
- Purpose: shared widget typing and enum helpers for forwarded HTML attrs, intents, and spacing classes.
- Key symbols: `HTMLAttrs` and related interfaces, `Intent`, `classForIntent()`, `Spacing`, and `classForSpacing()`.
- Dependencies/integration: imported across most widget components; `assertUnreachable` enforces exhaustive enum/string handling.
- Risks/study: `HTMLAttrs` includes an arbitrary key/value escape hatch, which improves flexibility but weakens static guarantees around attr placement.
