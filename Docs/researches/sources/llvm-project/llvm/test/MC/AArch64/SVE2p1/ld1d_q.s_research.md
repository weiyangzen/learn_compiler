# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1d_q.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1d_q.s`
Positive encoding test for `ld1d {zN.q}` with register-offset and `mul vl` addressing. It also shows the syntax alias without braces (`ld1d z23.q, ...`) normalizes to the braced form in disassembly.

Integration role: MC encoding and pretty-printer coverage for single-quad loads. Study note: the alias normalization is the most interesting behavior beyond raw bytes.
