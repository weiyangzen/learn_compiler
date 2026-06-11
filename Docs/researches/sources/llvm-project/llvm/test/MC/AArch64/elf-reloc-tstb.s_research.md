# Research: sources/llvm-project/llvm/test/MC/AArch64/elf-reloc-tstb.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/elf-reloc-tstb.s`
Purpose: verifies `tbz`/`tbnz` relocation kinds for LP64 and ILP32. Key relocation is `R_AARCH64_TSTBR14` or `P32_TSTBR14`; integration is test-bit branch fixup lowering, with risk that register width affects relocation selection incorrectly.
