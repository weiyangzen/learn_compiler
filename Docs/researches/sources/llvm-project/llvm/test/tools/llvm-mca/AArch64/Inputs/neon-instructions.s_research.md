# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/neon-instructions.s

Source group: `group-007032-d82ae04ebd5e`
Grouped report: `Docs/researches/groups/group-007032-d82ae04ebd5e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/neon-instructions.s`
This is the main AdvSIMD/NEON corpus: integer and FP vector arithmetic, reductions, comparisons, conversions, saturating ops, table lookups, lane moves, immediate moves, structured loads/stores, crypto-adjacent SIMD ops, and later extensions such as `sdot/udot` and `sqrdmlah`. Important symbols are the operand-shape patterns rather than labels: the file is rich in lane-indexed operands, narrowing/widening pairs (`*2`, `xtn`, `shll`), and structure memory forms (`ld1`-`ld4`, `st1`-`st4`). Integration-wise this is a foundational input for parser and `llvm-mca` coverage, but it mixes baseline NEON with optional subextensions, so feature selection is a real dependency; its sheer size also makes omissions or accidental duplicates hard to notice without automation.
