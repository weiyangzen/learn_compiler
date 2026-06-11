# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-perm.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-perm.s`
Purpose: encoding test for permutation primitives `uzp1/uzp2`, `trn1/trn2`, and `zip1/zip2` across all supported element widths. Important symbols are the “1 vs 2” low/high half selectors and the arrangement-dependent last-byte split between 64-bit and 128-bit vectors. Integration role is foundational lane-reordering coverage used heavily by vectorization backends and hand-written assembly; risk is no semantic tests for data behavior, only syntax/encoding. Study note: the opcode byte progression by mnemonic is especially regular here and useful for memorizing the permute family.
