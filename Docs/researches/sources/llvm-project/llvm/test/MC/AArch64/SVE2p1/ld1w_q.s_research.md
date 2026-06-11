# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1w_q.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1w_q.s`
Positive encoding file for `ld1w {zN.q}` with register-offset and `mul vl` addressing, plus alias normalization from unbraced syntax in disassembly.

Integration role: exact-byte and pretty-printer coverage for single-quad word loads. Study note: compare with `ld1d_q.s`; the main surface difference is address scaling.
