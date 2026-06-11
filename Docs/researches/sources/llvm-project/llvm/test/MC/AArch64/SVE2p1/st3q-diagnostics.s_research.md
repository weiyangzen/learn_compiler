# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st3q-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st3q-diagnostics.s`
Purpose: negative coverage for `st3q`. Symbols/config: uses `+sme2p1` in `RUN`; validates `p0..p7` restriction, rejects `/m`, and enforces immediate multiples of 3 within `[-24,21]`. Deps/integration: matcher regression for three-register structured `q` tuples. Risks/study: tuple-size-dependent immediates are easy to break in shared codegen tables.
