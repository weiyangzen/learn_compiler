# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_pdata_strip.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_pdata_strip.s`
Purpose: opposite case: SEH metadata attached to an unreachable local `func` in `.func` should be dead-stripped. Graph output is checked for empty `.func`, `.pdata`, and `.xdata` sections. Integration role: validates liveness propagation into COFF unwind records. Study note: `main` does not reference `func`, so unwind data should not survive.
