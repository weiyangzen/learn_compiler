# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1w_q.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1w_q.s`
Purpose: positive encoding coverage for SVE2.1-only `st1w {zN.q}`. Symbols/config: supports braced and unbraced aliases, `lsl #2`, base-only, and `mul vl` immediates with `p0..p7`. Deps/integration: encode/decode/canonicalization regression. Risks/study: another alias-normalization file where disassembly always prints braces.
