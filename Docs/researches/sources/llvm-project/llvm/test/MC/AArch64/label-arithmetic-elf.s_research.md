# Research: sources/llvm-project/llvm/test/MC/AArch64/label-arithmetic-elf.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/label-arithmetic-elf.s`
Purpose: positive ELF coverage for label-difference immediates. It checks public, private, function, and current-location labels across add/cmp/sub and shifted forms; integration is assembler-time constant folding for same-section differences, with study value in how private/public labels behave identically on ELF here.
