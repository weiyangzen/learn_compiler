# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/brkns-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkns-diagnostics.s`
Negative validator for flag-setting `brkns`, checking the same zeroing-only predication, tied-operand rule, and `.b`-only predicate typing as `brkn`. It ensures the `s` variant does not accidentally diverge in parser behavior.
