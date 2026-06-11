# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-trace-error.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-trace-error.s`
Negative parser test for `tsb`. It shows that `tsb` requires an operand and only accepts the named barrier operand `csync`, rejecting bare, symbolic, and numeric forms. This protects instruction-specific operand parsing rather than encoding.
