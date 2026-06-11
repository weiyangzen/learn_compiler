# Research: sources/llvm-project/llvm/test/MC/AArch64/CSSC/smax_64_imm.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/smax_64_imm.s`
Purpose: 64-bit immediate `smax` coverage. Important cases mirror the 32-bit file and also check `CHECK-UNKNOWN` when disassembled without the feature. Dependencies/integration: CSSC harness with `--print-imm-hex=false`. Risks/study notes: the explicit unknown-decoding checks make this slightly stronger than some sibling files.
