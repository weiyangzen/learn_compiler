# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/COFF_comdat_weak_def.yaml

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/COFF_comdat_weak_def.yaml`
Purpose: synthetic COFF object defining a 1-byte COMDAT code section `weakfunc` and external symbol `func` with `IMAGE_COMDAT_SELECT_ANY`. Integration role: fixture for duplicate/coalescing tests. Study note: section symbol is static; exported callable symbol is `func`.
