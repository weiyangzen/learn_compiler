# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r5/valid-fp64.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r5/valid-fp64.s`
Focused positive FP64 test for `mips32r5`, again confirming `D64`-variant instruction printing/encoding and `mfhc1/mthc1` support under `-mattr=+fp64`. It provides continuity across r2/r3/r5 for FP-width-controlled behavior.
