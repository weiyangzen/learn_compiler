# Research: sources/llvm-project/llvm/test/DebugInfo/AArch64/debugframeinfo.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/AArch64/debugframeinfo.s`
Ensures `.cfi_sections .debug_frame` emits unwind info into `.debug_frame` rather than `.eh_frame`, even with personality/LSDA directives present. Integration is `llvm-dwarfdump -debug-frame`; the test is more about section routing than contents.
