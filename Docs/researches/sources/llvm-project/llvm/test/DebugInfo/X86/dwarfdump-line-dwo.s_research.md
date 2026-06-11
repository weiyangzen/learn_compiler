# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-line-dwo.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-line-dwo.s`
Purpose: ensures `.debug_line.dwo` can be dumped either completely or starting from a specific contribution offset. Two back-to-back v4 line tables are encoded; the first full dump should show both, while `-debug-line=0x32` should show only the second. Dependencies are `.dwo` line-section selection and offset-based table lookup. Study note: this validates partial-section introspection, not just global dumps.
