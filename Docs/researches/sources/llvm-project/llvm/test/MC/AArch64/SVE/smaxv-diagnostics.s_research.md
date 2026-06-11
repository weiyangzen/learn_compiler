# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/smaxv-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/smaxv-diagnostics.s`
Negative reduction test for `smaxv`; it rejects width mismatches, invalid vector destinations like `v0.2d`, restricted-predicate misuse, and post-`movprfx` hazards. This mirrors `saddv`/`sminv` but with full width coverage including valid `.d` reduction.
