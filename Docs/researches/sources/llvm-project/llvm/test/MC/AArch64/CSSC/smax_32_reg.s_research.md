# Research: sources/llvm-project/llvm/test/MC/AArch64/CSSC/smax_32_reg.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/smax_32_reg.s`
Purpose: tests 32-bit register form of CSSC `smax`. Important cases cover same-register, mixed-register, and `wzr` encodings. Dependencies/integration: standard CSSC harness. Risks/study notes: pair with the immediate file to separate the two encodings.
