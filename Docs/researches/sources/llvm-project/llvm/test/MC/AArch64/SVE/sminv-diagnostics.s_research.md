# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sminv-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sminv-diagnostics.s`
Negative reduction test for `sminv`; it mirrors `smaxv-diagnostics.s` with width, destination, predicate, and `movprfx` hazard checks. It keeps parser and hazard rules symmetric for min reduction.
