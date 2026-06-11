# Research: sources/perfetto/ui/src/widgets/middle_ellipsis.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/middle_ellipsis.ts`
- Purpose: display long strings with preserved suffix and ellipsis in the middle rather than at the end.
- Key symbols: `MiddleEllipsisAttrs`, `replaceLeadingTrailingSpacesWithNbsp()`, and `MiddleEllipsis.view()` splitting `text` into left/right by `endChars`.
- Dependencies/integration: relies on `middle_ellipsis.scss`; optional children can append extra inline content.
- Risks/study: the component trims the original text before splitting, so outer whitespace is normalized except for replacement with NBSP inside the rendered fragments.
