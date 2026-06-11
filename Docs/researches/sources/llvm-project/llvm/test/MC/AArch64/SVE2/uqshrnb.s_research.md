# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqshrnb.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqshrnb.s`
Purpose: positive MC test for `uqshrnb` across widening sizes with boundary immediates. Important configuration is `--no-print-imm-hex` so disassembly matches the decimal immediates under FileCheck.
