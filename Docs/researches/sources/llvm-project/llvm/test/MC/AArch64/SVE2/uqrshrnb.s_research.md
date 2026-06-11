# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqrshrnb.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqrshrnb.s`
Purpose: positive test for `uqrshrnb` on `.h->.b`, `.s->.h`, `.d->.s` with boundary immediates. `llvm-objdump --no-print-imm-hex` is important here so FileCheck can match decimal immediates predictably.
