# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-line-dw-lns-copy.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-line-dw-lns-copy.s`
- Purpose/role: verifies `DW_LNS_copy` emits a row using current state, including discriminator, before later state changes and final end-sequence.
- Key points: small DWARF5 line table with one discriminator-setting extended opcode, one `DW_LNS_copy`, one special opcode, then `DW_LNE_end_sequence`. This isolates copy semantics from more complex line-program behavior.
