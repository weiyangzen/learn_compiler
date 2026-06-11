# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-recip.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-recip.s`
Purpose: scalar reciprocal and reciprocal-square-root family coverage: step (`frecps/frsqrts`), estimate (`frecpe/frsqrte`), reciprocal exponent (`frecpx`). Important config is `+neon,+fullfp16`; symbols cover half/single/double scalar classes. Integration role is scalar FP helper coverage complementary to vector `frsqrts/frecps`; risk is no unknown-feature or negative tests. Study note: `frecpx` is less commonly used and this file makes its encoding relationship to `frecpe` explicit.
