# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st4q.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st4q.s`
Purpose: positive encoding coverage for `st4q`. Symbols/config: `+sme2p1` or `+sve2p1`; tests 4-`q` tuples, `lsl #4`, base-only, and `mul vl` offsets, including wraparound `{z31.q, z0.q, z1.q, z2.q}`. Deps/integration: regression for the widest structured `q` store. Risks/study: useful counterpart to `st4q-diagnostics.s` when debugging tuple-list parsing.
