# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st4b-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st4b-diagnostics.s`
Negative coverage for four-register byte stores `st4b`, validating multiples-of-4 VL offsets in `[-32,28]`, no-shift scalar offset requirements, predicate restrictions, exact vector-count enforcement, sequential stride, and `movprfx` hazards. The new detail versus `st3*` is explicit “invalid number of vectors” coverage for overlong lists.
