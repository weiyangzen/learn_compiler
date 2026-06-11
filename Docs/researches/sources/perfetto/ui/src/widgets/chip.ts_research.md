# Research: sources/perfetto/ui/src/widgets/chip.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/chip.ts`
- Purpose: presentational chip/tag component with optional icon and remove affordance.
- Key symbols: `ChipAttrs`, `Chip.view()`, optional `Icon`, and removable close `Button` that calls `onRemove`.
- Dependencies/integration: uses `classForIntent`, `classNames`, `Icon`, `Button`, and `chip.scss`.
- Risks/study: `loading` is declared in `ChipAttrs` but never used; removal behavior is fully caller-controlled.
