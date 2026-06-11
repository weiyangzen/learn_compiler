# Research: sources/llvm-project/llvm/test/MC/RISCV/xtheadcondmov-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xtheadcondmov-valid.s`
Positive encode/decode test for `th.mveqz` and `th.mvnez` across RV32/RV64. It confirms mnemonic printing and raw encodings for one example of each opcode. Integration role is smoke-test coverage for `xtheadcondmov`. Risk: minimal operand-space exploration. Study note: the instruction shape is `rd, rs1, rs2`, unlike the Qualcomm forms that mix immediates and compression.
