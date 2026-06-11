# Research: sources/llvm-project/llvm/test/MC/MachO/AArch64/reloc-errors.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/reloc-errors.s`
Purpose: negative test for invalid Mach-O AArch64 relocations. It checks three diagnostics: conditional branch to external symbol, invalid `tbz` relocation, and unsupported `adr` fixup kind. Study note: this file documents assembler-side relocation legality rules, not encoding success paths.
