# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-by-elem-saturating-mul.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-by-elem-saturating-mul.s`
Purpose: covers scalar by-element `sqdmull`, `sqdmulh`, and `sqrdmulh`. Important symbols are the split between widening (`sqdmull`) and high-half return (`sqdmulh/sqrdmulh`) plus halfword vs word source classes. Integration role is complementary to the previous file, filling out scalar saturating multiply families; risk is no diagnostics or feature-negative coverage. Study note: the file highlights how rounding (`sqrdmulh`) differs from non-rounding high-half multiply by a small opcode change.
