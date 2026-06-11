# Research: sources/llvm-project/llvm/test/MC/LoongArch/Misc/tls-symbols.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Misc/tls-symbols.s`
Purpose: checks that using TLS relocation specifiers automatically marks referenced undefined symbols as `Type: TLS`. It exercises GD, LD, IE, LE, and descriptor-style modifiers in both absolute and PC-relative forms. Role: protects ELF symbol typing side effects in the assembler. Risk/study note: it verifies symbol table metadata, not relocation contents.
