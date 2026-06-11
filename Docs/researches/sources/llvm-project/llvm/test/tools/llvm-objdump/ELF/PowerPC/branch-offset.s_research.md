# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/PowerPC/branch-offset.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/PowerPC/branch-offset.s`
Purpose: checks PowerPC branch target formatting across 32/64-bit and big-/little-endian object encodings. Important symbols are `bl`, `b`, `bt`; the checks distinguish sign-extended 32-bit vs 64-bit printed addresses. Integration role is branch offset pretty-printing independent of object endianness; risk is address-width formatting changes.
