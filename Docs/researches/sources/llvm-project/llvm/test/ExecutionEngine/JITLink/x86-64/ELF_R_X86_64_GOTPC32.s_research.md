# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_R_X86_64_GOTPC32.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_R_X86_64_GOTPC32.s`
Purpose: verifies `_GLOBAL_OFFSET_TABLE_` PC-relative reference encoding. `main` uses `leal _GLOBAL_OFFSET_TABLE_(%rip), %ebx`, and the check compares the displacement to `_GLOBAL_OFFSET_TABLE_ - next_pc(main)`. Integration role: GOT-base materialization support. Study note: no actual GOT entries are needed.
