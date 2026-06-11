# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/histcnt.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/histcnt.s`
Purpose: positive coverage for `histcnt` on `.s/.d`, with explicit rejection both without SVE2 and with `+sme` alone. That extra `RUN` line matters: unlike many files in this subset, the instruction is not accepted as an SME alias. Integration role is feature-matrix regression coverage, not just encoding. Study note: this file is a good example of a test distinguishing SVE2-only from SVE2-or-SME instructions.
