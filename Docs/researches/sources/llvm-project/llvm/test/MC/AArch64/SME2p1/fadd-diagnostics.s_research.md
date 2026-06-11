# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fadd-diagnostics.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fadd-diagnostics.s`
Negative parser test for SME2p1 `fadd` tile-accumulate forms, run with `+sme-f16f16`. It checks matrix suffix legality, `w8..w11` tile selectors, index bounds `[0,7]`, and list-shape rules for `vgx2` versus `vgx4`. Study note: the first failure intentionally demonstrates that an apparently “out-of-range offset” case is preempted by an earlier suffix-validation error.
