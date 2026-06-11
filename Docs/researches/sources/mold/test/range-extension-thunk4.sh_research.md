# Research: sources/mold/test/range-extension-thunk4.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/range-extension-thunk4.sh`
Purpose: ensures no unnecessary `hello$thunk` symbol is emitted for ordinary DSO calls. Important symbols/config: simple PIC DSO `hello`, executable calls it; final symtab must not contain `hello$thunk`. Dependencies/integration: negative case for thunk synthesis. Risks/study notes: skipped on PPC because thunk conventions differ.
