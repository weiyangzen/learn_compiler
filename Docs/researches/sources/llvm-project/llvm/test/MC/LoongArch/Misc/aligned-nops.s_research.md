# Research: sources/llvm-project/llvm/test/MC/LoongArch/Misc/aligned-nops.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Misc/aligned-nops.s`
Purpose: checks that `.p2align 3` in executable text inserts a `nop` when the prior function body leaves the location only 4-byte aligned. Dependencies: object emission and `llvm-objdump -d`. Role: protects assembler padding policy for code sections. Study note: the test is intentionally minimal and focuses on the observable inserted instruction rather than relocations.
