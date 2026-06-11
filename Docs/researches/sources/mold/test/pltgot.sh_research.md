# Research: sources/mold/test/pltgot.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/pltgot.sh`
Purpose: tests taking the address of an imported function from PIC code in an executable. Important symbols/config: `foo()` passes `hello` function pointer to `ignore`, then main calls `hello()` from a DSO. Dependencies/integration: GOT/PLT function address materialization. Risks/study notes: runtime doesn’t print pointer equality, just ensures call path is valid.
