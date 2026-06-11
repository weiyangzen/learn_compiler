# Research: sources/mold/test/ifunc-funcptr.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/ifunc-funcptr.sh`
Purpose: validates function-pointer use of an IFUNC-returned function across PIE and non-PIE. Important symbols/config: `foo` IFUNC returns `real_foo` that returns `3`; helper `get_foo()` returns pointer, main calls through it. Dependencies/integration: checks IFUNC-to-function-pointer plumbing in both relocation models. Risks/study notes: complements address-equality tests with actual indirect call correctness.
