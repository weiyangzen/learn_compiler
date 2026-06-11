# Research: sources/llvm-project/llvm/test/MC/AArch64/CSSC/smin_32_imm.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/smin_32_imm.s`
Purpose: 32-bit immediate CSSC `smin` coverage. Important cases test zero, positive, and `-1` immediates. Dependencies/integration: standard CSSC harness with decimal-immediate printing. Risks/study notes: good mirror against `smax_32_imm.s` for opcode differences.
