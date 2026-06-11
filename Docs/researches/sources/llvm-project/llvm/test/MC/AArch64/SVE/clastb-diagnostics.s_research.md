# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/clastb-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/clastb-diagnostics.s`
Negative coverage for `clastb`, structurally identical to `clasta-diagnostics.s`: bad predicates, bad width pairings across scalar/FP/vector destinations, and movprfx unpredictability. Its main role is ensuring the `b` variant inherits the same operand discipline.
