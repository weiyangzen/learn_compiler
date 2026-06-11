# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_pdata_no_strip.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_pdata_no_strip.s`
Purpose: ensures SEH unwind metadata for a live function is kept. `main` is annotated with `.seh_*`; `show-graphs` must show a live `.xdata` block. Integration role: dead-strip correctness for COFF unwind sections. Risk: only `.xdata` presence is checked, not exact `.pdata` contents.
