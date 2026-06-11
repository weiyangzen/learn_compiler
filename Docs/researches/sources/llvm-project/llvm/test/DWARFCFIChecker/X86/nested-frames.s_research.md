# Research: sources/llvm-project/llvm/test/DWARFCFIChecker/X86/nested-frames.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/nested-frames.s`
Negative test for nested frames across pushed sections, focusing on register changes (`%rbp`, `%rsi`) whose unwinding rules are live but not updated by matching directives. It exercises state separation between outer and inner procedures.
