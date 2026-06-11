# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1w.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1w.s`
Purpose: positive encoding coverage for `st1w`. Symbols/config: feature gate `+sme2` or `+sve2p1`; tests 2-/4-vector lists, `lsl #2`, base-only, and signed `mul vl` offsets. Deps/integration: standard encode/decode/unknown suite coverage. Risks/study: compare with `st1h.s`/`st1d.s` to map element-size-dependent shift bits.
