# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/sat.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/sat.s`
Purpose: checks saturation-by-immediate instructions `xvsat.*` and `xvsat.*u` across widths. Role: protects immediate packing and mnemonic selection for saturation-limit operations. Study note: this file, plus `invalid-imm.s`, effectively documents lane-width-specific saturation immediate ranges.
