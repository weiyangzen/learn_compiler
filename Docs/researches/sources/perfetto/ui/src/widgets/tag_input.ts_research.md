# Research: sources/perfetto/ui/src/widgets/tag_input.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/tag_input.ts`
- Purpose: chip/tag editor where tags are rendered inline before a text input, supporting optional controlled text state.
- Key symbols: `TagInputAttrs` exposes `tags`, `onTagAdd`, `onTagRemove`, optional `value`/`onChange`, `leftIcon`, and `renderTag`.
- Dependencies/integration: uses `findRef` to focus inner input when container is clicked, `Chip`, `Stack`, and `Icon`; default tag renderer double-clicks to reinsert a tag into the input when `onChange` exists.
- Risks/study notes: Enter adds raw `el.value` without trimming before callback even though emptiness check uses `trim()`; uncontrolled mode clears DOM value directly; backspace deletes last tag only when input is empty.
