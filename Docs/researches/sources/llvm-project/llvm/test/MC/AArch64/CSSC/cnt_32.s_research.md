# Research: sources/llvm-project/llvm/test/MC/AArch64/CSSC/cnt_32.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/cnt_32.s`
Purpose: positive CSSC test for 32-bit `cnt`. Important cases span `w0`, `w21`, `w23`, and `wzr`, with feature-gating diagnostics mirrored from other CSSC files. Dependencies/integration: `llvm-mc`/`llvm-objdump`, `+v9.4a`. Risks/study notes: scalar `cnt` here is not the vector AdvSIMD mnemonic; context comes entirely from opcode/feature space.
