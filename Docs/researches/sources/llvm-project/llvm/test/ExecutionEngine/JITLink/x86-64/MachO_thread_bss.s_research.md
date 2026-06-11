# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_thread_bss.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_thread_bss.s`
Purpose: checks that Mach-O `__thread_bss` is treated as zero-fill. Symbol `X` is declared with `.tbss`, and check expects zero. Integration role: TLS zero-fill section handling. Risk: only zero-initialization is covered, not TLS access semantics.
