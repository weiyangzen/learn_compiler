# Research: sources/mold/test/weak-undef.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/weak-undef.sh`
Purpose: baseline weak undefined behavior in PIE and non-PIE executables. Important symbols/config: weak `foo()` in two mains, optional provider object `c.o`; outputs should be `-1` without provider and `2` with provider. Dependencies/integration: executable weak binding semantics. Risks/study notes: covers both PIC and non-PIC codegen.
