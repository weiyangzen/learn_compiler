# Research: sources/llvm-project/llvm/test/MC/RISCV/XTHeadBa-valid.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/XTHeadBa-valid.s`
Purpose: valid encoding/disassembly test for `th.addsl` across all four immediate values. Important configuration is `-mattr=+xtheadba` on RV32 and RV64; the only symbol-level content is instruction variants with immediates `0..3`. Integration role: extension opcode/operand encoder coverage. Risk/study note: paired with the invalid file, it defines the accepted immediate domain exactly.
