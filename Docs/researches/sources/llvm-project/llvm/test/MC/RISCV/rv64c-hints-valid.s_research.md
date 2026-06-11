# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64c-hints-valid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64c-hints-valid.s`
Small positive test showing `c.slli x0, 63` is accepted and printed canonically, effectively covering a hint encoding. Its role is to lock down acceptance of architecturally special-but-legal compressed patterns.
