# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/rev-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rev-diagnostics.s`
Negative `movprfx`-hazard test for unpredicated `rev`; both predicated and unpredicated `movprfx` predecessors are rejected as unpredictable. This is not operand validation but sequencing validation in the assembler’s hazard checker.
