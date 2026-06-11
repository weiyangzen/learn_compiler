# Research: sources/mold/test/gnu-property.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gnu-property.sh`
Purpose: checks `.note.gnu.property` leads to a `GNU_PROPERTY` program header. Important symbols/config: non-PIE executable; if section absent on this toolchain the test skips, otherwise segment must exist. Dependencies/integration: ELF note-to-segment propagation. Risks/study notes: toolchain-dependent because compilers may omit the note entirely.
