# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_static_var.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_static_var.s`
Purpose: debug-log test that a local `.data` symbol `var` becomes a graph symbol with local scope. `main` is unrelated; `FileCheck` inspects symbol-creation output. Integration role: covers COFF static data symbol visibility. Risk: output-format sensitivity.
