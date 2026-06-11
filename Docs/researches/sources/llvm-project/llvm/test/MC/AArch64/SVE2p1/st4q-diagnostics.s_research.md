# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st4q-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st4q-diagnostics.s`
Purpose: negative coverage for `st4q`. Symbols/config: same predicate restrictions as `st2q/st3q`, with immediate multiples of 4 in `[-32,28]`. Deps/integration: validates four-register tuple matching and offset rules. Risks/study: four-way tuple rules mirror the older multi-vector store family, so shared validation bugs are possible.
