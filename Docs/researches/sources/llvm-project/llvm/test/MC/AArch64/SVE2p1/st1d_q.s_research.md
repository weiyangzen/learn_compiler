# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1d_q.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1d_q.s`
Purpose: positive encoding coverage for single-`q` `st1d`. Symbols/config: only `+sve2p1` is required; accepts braced and unbraced `zN.q` spelling, register-offset `lsl #3`, base-only, and `mul vl` immediates. Deps/integration: encode/decode and canonical disassembly tests for the alias form. Risks/study: alias normalization to `{ zN.q }` is a key behavior pinned here.
