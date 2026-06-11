# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st3q.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st3q.s`
Purpose: positive encoding coverage for `st3q`. Symbols/config: feature gate `+sme2p1` or `+sve2p1`; covers three-`q` tuples, `lsl #4`, base-only, and `mul vl` offsets including wraparound tuple `{z31.q, z0.q, z1.q}`. Deps/integration: end-to-end MC regression for 3-way structured stores. Risks/study: wraparound tuple spelling is canonicalized as a range when possible, but not when wrapping.
