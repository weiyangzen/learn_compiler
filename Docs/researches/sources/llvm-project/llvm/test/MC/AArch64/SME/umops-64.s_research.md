# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/umops-64.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/umops-64.s`
Positive `umops` coverage for `.d` destinations with `+sme-i16i64`. It establishes the 64-bit encoding table, disassembly spelling, and feature requirements for halfword-source unsigned outer products. Study note: operand legality is unchanged from `umopa-64.s`; only opcode selection differs.
