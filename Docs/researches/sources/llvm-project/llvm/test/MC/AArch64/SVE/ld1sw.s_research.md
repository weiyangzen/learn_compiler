# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sw.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sw.s`
Positive test for shared `ld1sw` forms under `+sve` and `+sme`. It exercises base, `mul vl`, and scalar+scalar `lsl #2` addressing, so its integration role is checking the assembler/disassembler contract for the non-SVE-only subset.
