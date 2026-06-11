# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/srshr.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/srshr.s`
Positive regression for `srshr` across widths with endpoint immediates, stable decimal disassembly, feature gating, and legal `movprfx` adjacency. It pins the full assembler/encoder/disassembler contract for the signed rounding shift-right immediate family.
