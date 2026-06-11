# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/predicate-as-counter-aliases.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/predicate-as-counter-aliases.s`
Purpose: alias coverage for `pnN` predicate-as-counter spellings in loads/stores, moves, and `pfalse`. It verifies they canonicalize to ordinary `pN` operands in disassembly and share encodings. Study note: this file is about parser aliasing only; it does not introduce distinct opcodes.
