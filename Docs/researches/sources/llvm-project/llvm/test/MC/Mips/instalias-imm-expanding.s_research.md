# Research: sources/llvm-project/llvm/test/MC/Mips/instalias-imm-expanding.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/instalias-imm-expanding.s`
Huge alias-expansion test for immediate forms of arithmetic/logical/comparison mnemonics in MIPS and microMIPS, with `-show-inst`. It verifies when aliases become single-immediate instructions (`addi`, `addiu`, `andi`, `ori`, `xori`, `slti`, `sltiu`) versus synthesized `lui`/`ori` plus register-register op, and it checks the final internal `MCInst` opcode names. Integration role is alias lowering correctness and cost model boundaries for literal sizes; risk is sheer breadth and redundancy.
