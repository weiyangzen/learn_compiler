# Research: sources/llvm-project/llvm/test/MC/AArch64/elf-extern.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/elf-extern.s`
Purpose: checks that undefined external functions still produce normal ELF relocations when called. Key symbol is `memcpy` referenced by `bl`; integration spans CFI/function metadata and `R_AARCH64_CALL26` emission, with risk around treating externs differently from globals.
