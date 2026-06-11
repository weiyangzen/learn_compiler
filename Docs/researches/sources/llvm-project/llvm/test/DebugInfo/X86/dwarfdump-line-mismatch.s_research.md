# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-line-mismatch.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-line-mismatch.s`
Purpose: warns when CU address size and actual line-table address size disagree. On `i686-linux-gnu`, `.debug_info` claims 8-byte addresses, but MC-generated `.debug_line` uses 4-byte addresses; expected output is a mismatch warning. Dependency is cross-check logic between unit metadata and line-table header/program encoding. Risk: without this, consumers may silently decode addresses incorrectly.
