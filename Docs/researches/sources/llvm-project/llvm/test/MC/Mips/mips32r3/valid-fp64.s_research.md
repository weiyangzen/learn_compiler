# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r3/valid-fp64.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r3/valid-fp64.s`
Positive FP64-mode test for `mips32r3`, structurally matching the r2 version and checking `D64` printer/encoder selection plus `mfhc1/mthc1`. Integration role: verify that r3 CPU selection does not regress explicit `+fp64` behavior.
