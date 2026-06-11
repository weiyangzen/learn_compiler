# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/brkn-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/brkn-diagnostics.s`
Negative coverage for `brkn`, verifying it only supports zeroing predication, has a tied destination/fourth operand, and only accepts `.b` predicates. The tied-operand check is the key semantic constraint preserved here.
