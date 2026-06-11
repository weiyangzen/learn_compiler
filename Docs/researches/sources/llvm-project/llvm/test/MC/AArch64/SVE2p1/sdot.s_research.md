# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sdot.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sdot.s`
Purpose: positive encoding coverage for `sdot` with lane and full-vector forms. Symbols/config: feature gate `+sme2` or `+sve2p1`; includes `movprfx`-preceded cases and plain forms, all on `z?.s, z?.h, z?.h[imm]` or `z?.h`. Deps/integration: validates assembler, decoder, and prefixed instruction compatibility. Risks/study: useful as a lane-form encoding reference distinct from the unindexed form.
