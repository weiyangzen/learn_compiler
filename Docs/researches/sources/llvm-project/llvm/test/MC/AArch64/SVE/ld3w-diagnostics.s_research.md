# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3w-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3w-diagnostics.s`
Negative parser coverage for `ld3w`. The file pins multiple-of-3 `mul vl` limits, `lsl #2` scalar+scalar addressing, three-register sequential-list rules, restricted predicates, and `movprfx` rejection; it is a spec lock for operand-shape diagnostics.
