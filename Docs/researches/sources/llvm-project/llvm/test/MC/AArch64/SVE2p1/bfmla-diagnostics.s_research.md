# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmla-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmla-diagnostics.s`
Negative test for BF16 multiply-accumulate. It checks lane index range `[0,7]`, restricted lane-source registers `z0.h..z7.h`, width constraints, and the predicated-movprfx unpredictability rule.

Integration role: valuable because it covers both scalar-lane and full-vector operand variants plus adjacency hazards. Study note: restricted lane-source register bank is an important encoding constraint, not just syntax sugar.
