# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-fp-encoding-error.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-fp-encoding-error.s`
- Purpose: ensures invalid FP immediate spelling `#-0.0` is rejected for scalar `fmov`.
- Important symbols/configuration: `RUN` expects failure on iOS 8 triple; tests `fmov s0, #-0.0` and `fmov d0, #-0.0`.
- Dependencies/integration role: guards immediate-parser validation for FP move encodings.
- Risks: tiny scope, only one invalid constant pattern.
- Study notes: useful reminder that not every textual FP literal has an encodable `fmov` immediate alias.
