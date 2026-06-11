# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqadd.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqadd.s`
Positive `sqadd` matrix; it exercises register-register saturating add for all widths plus immediate forms, including canonicalization of `#255, lsl #8` to `#65280` on wider widths. It integrates as both encoding and assembler pretty-print coverage for saturating immediate folding.
