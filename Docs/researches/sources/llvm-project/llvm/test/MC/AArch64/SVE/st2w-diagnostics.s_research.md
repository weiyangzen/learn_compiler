# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st2w-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st2w-diagnostics.s`
Negative diagnostics for word pair stores `st2w`, checking multiples-of-2 VL offsets `[-16,14]`, `lsl #2` scalar offsets, restricted predicates, valid two-register lists, contiguous numbering, and `movprfx` hazards. This is the width-`w` counterpart of the other `st2*` negative files and documents which diagnostics are invariant versus size-derived.
