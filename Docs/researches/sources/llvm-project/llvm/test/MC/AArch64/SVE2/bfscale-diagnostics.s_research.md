# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/bfscale-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bfscale-diagnostics.s`
Negative test for `bfscale`, focusing on half-precision-only operand widths, restricted predicates `p0..p7/m`, tied destination/source register, and rejection of zeroing predicates. It exercises a less common extension flag, `+sve-bfscale`, and thus is valuable feature-gating coverage.
