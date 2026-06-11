# Research: sources/llvm-project/llvm/test/MC/AArch64/CSSC/umax_64_imm.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/umax_64_imm.s`
Purpose: 64-bit immediate CSSC `umax` coverage. Important cases mirror the 32-bit file with `x` registers and `#255`; unknown-decoding checks are present. Dependencies/integration: CSSC harness. Risks/study notes: feature-off disassembly behavior is explicitly asserted.
