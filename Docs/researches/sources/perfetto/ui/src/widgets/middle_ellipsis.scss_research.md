# Research: sources/perfetto/ui/src/widgets/middle_ellipsis.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/middle_ellipsis.scss`
- Purpose: layout styling for middle-ellipsis text, splitting left and right fragments into separate spans.
- Key symbols/config: `.pf-middle-ellipsis`, `.pf-middle-ellipsis-left`, `.pf-middle-ellipsis-right`, `.pf-middle-ellipsis-extras`.
- Dependencies/integration: paired with `MiddleEllipsis`.
- Risks/study: CSS assumes the right fragment should never shrink; truncation pressure is pushed entirely onto the left fragment.
