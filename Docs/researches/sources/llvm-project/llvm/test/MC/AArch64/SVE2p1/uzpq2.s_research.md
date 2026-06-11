# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uzpq2.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uzpq2.s`
Purpose: positive encoding coverage for `uzpq2` across `.b/.h/.s/.d`. Symbols/config: feature gate `+sme2p1` or `+sve2p1`; same-width three-vector forms only. Deps/integration: encode/decode regression for the second-half variant. Risks/study: compare with `uzpq1.s` to isolate the opcode nibble controlling lane-half selection.
