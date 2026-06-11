# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/qshrn-diagnostics.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/qshrn-diagnostics.s`
- Purpose: exhaustive negative diagnostics for narrowing saturating shift-right families: `sqrshrn`, `sqrshrun`, `sqshrn`, `sqshrun`, `uqrshrn`, `uqshrn`.
- Important symbols/configuration: checks invalid widths, mismatched tuple suffixes, invalid tuple element types, immediate ranges that depend on source width, even-register tuple rules, and `movprfx` incompatibility.
- Dependencies/integration: assembler semantic coverage with precise error wording.
- Risks/study notes: immediate range is one of the key encoded semantics here: `[1,8]` for `.h -> .b` and `[1,16]` for `.s -> .h` in covered cases.
