# Research: sources/llvm-project/llvm/test/MC/RISCV/xrivosvizip-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xrivosvizip-valid.s`
Positive encode/decode coverage for experimental `xrivosvizip` on both RV32 and RV64. It checks all six mnemonics with and without mask, plus two cases proving source-source overlap is accepted. Integration role is vector custom-extension opcode coverage and mask-form parsing. Risk: experimental extension names and encodings may churn. Study note: this file and the invalid one together define the operand overlap contract very clearly.
