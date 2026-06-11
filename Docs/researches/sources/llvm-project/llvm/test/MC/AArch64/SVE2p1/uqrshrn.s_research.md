# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uqrshrn.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uqrshrn.s`
Purpose: positive encoding coverage for `uqrshrn`. Symbols/config: feature gate `+sme2` or `+sve2p1`; representative shift immediates and tuple placements. Deps/integration: encode/decode/no-hex output regression. Risks/study: useful immediate-encoding reference for unsigned narrowing.
