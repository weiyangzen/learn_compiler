# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-fpu-instructions.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-fpu-instructions.s`
- Purpose: broad encode/decode coverage for microMIPS FPU instructions in both endiannesses.
- Important symbols/config: dual `CHECK-EL`/`CHECK-EB` runs with `-show-encoding -show-inst -mattr=micromips -mcpu=mips32r2`; covers arithmetic, memory ops, branches (`bc1f`/`bc1t`), conversions, register transfers, conditional moves, fused ops, and compare predicates, often checking the selected `MCInst` mnemonic such as `CEIL_W_S_MM`, `MFC1_MM`, `C_EQ_D32_MM`.
- Integration/risk/study notes: this is a table-style contract for opcode selection and endian byte order; if TableGen patterns or printer names drift, many independent FPU subfamilies will fail here.
