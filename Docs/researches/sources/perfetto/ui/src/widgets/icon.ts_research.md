# Research: sources/perfetto/ui/src/widgets/icon.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/icon.ts`
- Purpose: thin icon component around an `<i>` tag with icon name as text content.
- Key symbols: `IconAttrs`, `Icon.view()`, `filled`, `intent`, and class synthesis via `classNames(classForIntent(...))`.
- Dependencies/integration: used nearly everywhere across widgets; styling is in `icon.scss`.
- Risks/study: no validation of icon names; caller controls raw icon string.
