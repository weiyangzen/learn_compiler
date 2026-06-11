# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_ehframe_basic.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_ehframe_basic.s`
Purpose: debug-log test for basic `.eh_frame` parsing on ELF/x86-64, expecting two FDE keep-alive edges. `foo` throws, `main` has personality/LSDA and catch path, producing both `.eh_frame` and `.gcc_except_table` content. Dependencies are absolute `bar` and `_ZTIi`. Integration role: validates EH-frame parsing, personality/LSDA associations, and liveness propagation; risk is mostly debug-log dependence.
