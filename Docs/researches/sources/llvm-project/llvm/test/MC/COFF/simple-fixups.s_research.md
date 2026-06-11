# Research: sources/llvm-project/llvm/test/MC/COFF/simple-fixups.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/simple-fixups.s`
Purpose: verifies relocations are kept for function references when `-incremental-linker-compatible` is enabled. Important symbols are `_foo`, `_bar`, `_baz`, especially `_baz`’s self-call; integration is pointer-to-function correctness under incremental linking, with risk around folding same-section function references too aggressively.
