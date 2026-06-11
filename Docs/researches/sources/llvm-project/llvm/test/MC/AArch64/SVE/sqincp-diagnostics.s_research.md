# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincp-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincp-diagnostics.s`
Negative test for `sqincp`; it validates scalar/vector destinations, predicate qualification rules, and rejects predicated-`movprfx` predecessors for vector form. This is the increment counterpart to `sqdecp-diagnostics.s`.
