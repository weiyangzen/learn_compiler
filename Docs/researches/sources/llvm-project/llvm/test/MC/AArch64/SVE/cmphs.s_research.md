# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmphs.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmphs.s`
Positive MC coverage for `cmphs` across vector/vector and vector/immediate encodings. Dependencies are the standard `llvm-mc`/`llvm-objdump`/`FileCheck` harness plus `+sve`/`+sme`; study this beside `cmphi.s` to see which opcode bits distinguish `>` from `>=`.
