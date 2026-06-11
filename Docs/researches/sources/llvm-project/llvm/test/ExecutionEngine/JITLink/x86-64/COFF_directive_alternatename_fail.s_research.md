# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_directive_alternatename_fail.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_directive_alternatename_fail.s`
Purpose: control case proving failure without the alternatename directive. Same unresolved `foo` call remains and must produce “Symbols not found: [ foo ]”. Integration role: pairs with the previous test to isolate directive behavior. Risk: diagnostic-text coupling.
