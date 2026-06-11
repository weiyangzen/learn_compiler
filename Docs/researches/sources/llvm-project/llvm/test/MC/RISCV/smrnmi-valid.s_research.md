# Research: sources/llvm-project/llvm/test/MC/RISCV/smrnmi-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/smrnmi-valid.s`
Purpose: positive encoding/disassembly test for `mnret` under `+smrnmi`. Important symbols/config: uses `-M no-aliases` and object round-trip on RV32/RV64. Dependencies/integration: baseline MC support test for the Smrnmi extension; risk/study note: one-instruction scope.
