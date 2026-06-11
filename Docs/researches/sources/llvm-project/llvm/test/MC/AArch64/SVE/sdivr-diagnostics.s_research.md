# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sdivr-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sdivr-diagnostics.s`
Negative `sdivr` twin to `sdiv-diagnostics`; it enforces the same width, tied-operand, and predicate restrictions for the reversed divide form. This keeps parser rules aligned across the opcode pair.
