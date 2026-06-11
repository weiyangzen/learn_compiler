# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1w.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1w.s`
Purpose: positive encoding coverage for `stnt1w`. Symbols/config: enabled by `+sme2` or `+sve2p1`; covers `lsl #2`, base-only, and `mul vl` forms for 2- and 4-vector lists. Deps/integration: round-trip encode/decode and unknown fallback checks. Risks/study: good NT-store reference for word-width scaling.
