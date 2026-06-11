# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/faddqv-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/faddqv-diagnostics.s`
Negative test for floating reduction `faddqv`. It enforces restricted predicates, `v`-only destinations, and matching FP element widths between destination and `z` source.

Integration role: parser validation for FP `*qv` reductions. Study note: unlike integer `addqv`, valid widths are FP-centric `.h/.s/.d`.
