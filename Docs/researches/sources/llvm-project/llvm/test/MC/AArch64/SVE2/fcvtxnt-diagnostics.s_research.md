# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtxnt-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtxnt-diagnostics.s`
Purpose: negative tests for `fcvtxnt`, covering invalid widths, `/z` requiring newer ISA, restricted predicates, and illegal use after `movprfx`. Integration role is semantic validation for the narrowing “top” conversion form. Risk is repeated reliance on exact error text, especially around feature-level diagnostics. Study note: the bad cases mirror `fcvtx` but add MOVPRFX sequencing constraints.
