# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fdot-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fdot-diagnostics.s`
Negative test for `fdot`. It checks lane index range `[0,3]` for `.h` lane sources and rejects invalid destination/source width combinations.

Integration role: parser validation for floating dot-product forms. Study note: `.s <- .h,.h` is the key widening pattern, with a smaller lane range than BF16 lane ops.
