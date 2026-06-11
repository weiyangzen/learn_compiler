# Research: sources/llvm-project/llvm/test/MC/AArch64/CSSC/smax_32_imm.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/smax_32_imm.s`
Purpose: tests 32-bit immediate form of CSSC `smax`. Important cases include edge immediates `#0`, `#85`, `#59`, and `#-1`; `--print-imm-hex=false` keeps textual expectations decimal. Dependencies/integration: `llvm-mc`, `llvm-objdump`, CSSC gating. Risks/study notes: this file documents signed immediate acceptance, including `-1`.
