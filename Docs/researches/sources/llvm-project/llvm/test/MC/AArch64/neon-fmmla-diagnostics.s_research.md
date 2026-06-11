# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-fmmla-diagnostics.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-fmmla-diagnostics.s`
Purpose: negative test for half-precision `fmmla` under `+f16mm`. Important symbols are invalid destination kinds (`.8b`, `.8s`, `.8d`) and mismatched source shapes, with diagnostic class split between operand invalidity and vector-qualifier invalidity. Integration role is semantic validation for the pure FP16 matrix multiply form (`v?.8h` destination and sources); risk is narrow coverage around only one register set and no boundary/lane concerns. Study note: compare this with the H-to-S diagnostics to see the two distinct FMMLA variants LLVM supports.
