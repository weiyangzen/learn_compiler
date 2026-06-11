# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/tblq.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/tblq.s`
Purpose: positive encoding coverage for `tblq` across `.b/.h/.s/.d`. Symbols/config: feature gate `+sme2p1` or `+sve2p1`; source table is a single braced vector `{zN.<t>}` and index vector matches width. Deps/integration: encoding, decode, unknown fallback, and round-trip tests. Risks/study: useful to contrast with `tbxq.s`, which uses an unbraced middle operand.
