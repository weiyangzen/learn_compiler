# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/floating-point.s

Source group: `group-007073-4e1bb451ef37`
Grouped report: `Docs/researches/groups/group-007073-4e1bb451ef37_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/floating-point.s`
- Purpose: input fixture covering `F` and `D` extension mnemonics without performance assertions.
- Important symbols/configuration: includes FP loads/stores, arithmetic, fused ops, conversions between FP and integer widths, moves, sign-injection, compares, and classify; only single and double precision appear.
- Dependencies and integration: likely intended as reusable source for tests that need representative FP op coverage without half-precision or `Zfa` requirements.
- Risks and study notes: this is a narrower surface than the generic-ooo FP test, so any downstream consumer using only this fixture will miss `zfh`/`zfa` behavior and related canonicalization cases.
