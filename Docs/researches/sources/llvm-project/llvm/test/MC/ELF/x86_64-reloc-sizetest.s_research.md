# Research: sources/llvm-project/llvm/test/MC/ELF/x86_64-reloc-sizetest.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/x86_64-reloc-sizetest.s`
Purpose: regression ensuring a relocation addend that barely exceeds signed 32-bit immediate space is still encoded with the correct relocation kind/value. It protects x86_64 fixup-size checks near `0x80000000`.
