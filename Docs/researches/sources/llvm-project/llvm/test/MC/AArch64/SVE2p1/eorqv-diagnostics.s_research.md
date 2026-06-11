# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/eorqv-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/eorqv-diagnostics.s`
Negative test for `eorqv`, checking restricted predicates, invalid destination register class, and element-width mismatches.

Integration role: parser validation for another reduction-to-`v` instruction. Study note: its structure matches `addqv/andqv`, so the main difference is opcode selection.
