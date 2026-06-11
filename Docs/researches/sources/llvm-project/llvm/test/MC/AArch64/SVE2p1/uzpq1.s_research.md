# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uzpq1.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/uzpq1.s`
Purpose: positive encoding coverage for `uzpq1` across `.b/.h/.s/.d`. Symbols/config: enabled by `+sme2p1` or `+sve2p1`; tests same-width three-vector forms over several register numbers. Deps/integration: encode/decode and unknown fallback coverage. Risks/study: pair with `uzpq2.s` to understand first-vs-second-half opcode differences.
