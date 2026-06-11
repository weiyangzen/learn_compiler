# Research: sources/mold/test/ifunc-noplt.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/ifunc-noplt.sh`
Purpose: tests IFUNC calls from `-fno-plt` code. Important symbols/config: IFUNC `foo` resolves to `hello`; PIE and non-PIE executables must print “Hello world”. Dependencies/integration: covers no-PLT call sequences with IFUNC relocations. Risks/study notes: this path often differs materially from standard PLT calls.
