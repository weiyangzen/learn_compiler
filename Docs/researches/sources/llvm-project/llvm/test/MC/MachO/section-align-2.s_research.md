# Research: sources/llvm-project/llvm/test/MC/MachO/section-align-2.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/section-align-2.s`
Purpose: tests inter-section padding and section start addresses with `.data`, `.align`, and `.org`. Symbols `foo`, `bar`, and `baz` verify that `__data` begins at address `0x4`, `bar` lands at `0xC`, and `__const` follows at `0xD`. Integration role: section packing and file-offset/address accounting.
