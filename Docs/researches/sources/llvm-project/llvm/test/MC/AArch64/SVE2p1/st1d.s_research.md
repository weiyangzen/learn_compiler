# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1d.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1d.s`
Purpose: positive encoding coverage for `st1d`. Symbols/config: feature gate `+sme2` or `+sve2p1`; covers 2-register and 4-register lists, `lsl #3`, base-only, and `mul vl` offsets. Deps/integration: validates MC encode/decode and unknown decode when features are off. Risks/study: useful for studying tuple-list encoding at the widest scalar element size.
