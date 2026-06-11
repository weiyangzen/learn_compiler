# Research: sources/llvm-project/llvm/test/DebugInfo/X86/debug-cu-index-unknown-section.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-cu-index-unknown-section.s`
Purpose: ensures `llvm-dwarfdump -debug-cu-index` can print unknown section column IDs instead of failing. The hand-built v2 `.debug_cu_index` uses section ID `9` plus normal `DW_SECT_INFO`; expected dump labels the former as `Unknown: 9` and still prints ranges. Dependency is dwarfdump’s index table pretty-printer. Risk/study note: useful for forward-compatibility and malformed/extended inputs; output wording is the fragile part.
