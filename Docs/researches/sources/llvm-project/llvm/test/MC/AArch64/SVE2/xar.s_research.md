# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/xar.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/xar.s`
Positive encoding test for `xar` across `.b/.h/.s/.d` min/max immediates, plus compatibility with unpredicated `movprfx`. It uses `--no-print-imm-hex` for stable objdump output and checks feature gating for `+sve2` or `+sme`.

Integration role: validates assembler, disassembler, and byte encoding of an immediate-bearing SVE2 instruction. Study note: min/max immediate examples expose how lane width scales the accepted immediate domain.
