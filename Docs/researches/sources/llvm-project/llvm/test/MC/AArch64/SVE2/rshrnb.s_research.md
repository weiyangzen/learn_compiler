# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/rshrnb.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rshrnb.s`
Purpose: positive encode/decode coverage for `rshrnb` across all legal width ladders and edge immediates. `--no-print-imm-hex` ensures stable decimal rendering for FileCheck. Integration role is binary regression coverage for bottom-half rounding shift-right narrow. Study note: the highest legal immediates (`8/16/32`) are encoded explicitly, which is valuable for boundary testing.
