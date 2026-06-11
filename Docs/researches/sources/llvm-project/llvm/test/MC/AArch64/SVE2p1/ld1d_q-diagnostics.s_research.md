# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1d_q-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1d_q-diagnostics.s`
Negative test for scalar-list `ld1d {zN.q}`. It enforces restricted predicates `p0..p7`, rejects bad predication forms, and checks `mul vl` immediate range `[-8,7]`.

Integration role: parser validation for the `q`-suffixed single-register load form, distinct from PN-counter structured loads. Study note: this is a plain `p` predicate, not `pn`.
