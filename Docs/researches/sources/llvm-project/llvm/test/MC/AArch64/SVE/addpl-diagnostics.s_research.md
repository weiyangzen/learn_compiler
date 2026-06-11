# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/addpl-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/addpl-diagnostics.s`
Negative coverage for scalar `addpl`, checking the immediate index range `[-32,31]` and rejecting register operands in the immediate slot. This file mainly protects AArch64 parser immediate validation for predicate-length-scaled scalar addressing.
