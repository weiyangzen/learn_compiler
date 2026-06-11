# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1w_q-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1w_q-diagnostics.s`
Negative test for `ld1w {zN.q}`. It enforces restricted predicates `p0..p7`, rejects invalid predication forms, and checks `mul vl` immediate range `[-8,7]`.

Integration role: parser validation for the quad-word single-register load form. Study note: this is the word-sized sibling of `ld1d_q-diagnostics.s`.
