# Research: sources/llvm-project/llvm/test/MC/RISCV/xtheadcmo-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xtheadcmo-valid.s`
Positive encode/decode coverage for T-Head cache-management operations on RV32 and RV64. It verifies all major dcache/icache/l2cache variants, including register-operand forms and operand-less whole-cache ops. Integration role is opcode map coverage for `xtheadcmo`. Risk: no alias or relocation behavior exists here, so the file is a straight encoding table. Study note: the mnemonic families encode operation kind directly (`c`, `i`, `ci`, `cpa`, `ipa`, etc.), making this a good reference list.
