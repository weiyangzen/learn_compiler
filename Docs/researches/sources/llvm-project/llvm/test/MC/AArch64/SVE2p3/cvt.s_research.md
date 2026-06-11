# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/cvt.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/cvt.s`
- Purpose: positive MC coverage for SVE2p3/SME2p3 conversion instructions, including narrowing/interleaving FP-to-int and integer-to-FP conversions.
- Important symbols/configuration: feature-gated by `+sve2p3` or `+sme2p3`; covers `fcvtzsn`, `fcvtzun`, `scvtf`, `scvtflt`, `ucvtf`, `ucvtflt` across supported size progressions.
- Dependencies/integration: tests full assembler/object/disassembler pipeline and re-encoding stability; tuple operands like `{ z0.h, z1.h }` are central syntax.
- Risks/study notes: positive coverage is systematic across lower and upper register ranges; pairing with the diagnostics file is necessary to understand invalid tuple shapes and `movprfx` restrictions.
