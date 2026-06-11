# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_self_relocation.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_self_relocation.s`
Purpose: Mach-O fixture exercising self-referential RIP-relative relocations and comparing addresses formed inside `_form_func_ptr` and outside in `_other`. `_main` returns nonzero if the two computed pointers differ. Integration role: relocation correctness for references to the defining function itself. Risk: no JITLink-specific checks in the source, but behavior depends on exact PC-relative fixups.
