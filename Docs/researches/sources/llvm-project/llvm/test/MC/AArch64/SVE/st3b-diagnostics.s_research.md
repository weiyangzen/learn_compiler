# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st3b-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st3b-diagnostics.s`
Negative assembler test for triple-byte stores `st3b`, introducing multiples-of-3 VL offsets over `[-24,21]` and stricter three-register sequential-stride validation. It also checks no-shift scalar offset form, restricted predicates, malformed vector-list counts/classes, and `movprfx` unpredictability, so it is the first file here where list-contiguity rules become especially prominent.
