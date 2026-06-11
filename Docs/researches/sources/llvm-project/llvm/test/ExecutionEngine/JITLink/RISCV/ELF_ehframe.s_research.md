# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_ehframe.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_ehframe.s`
Purpose: debug-only `.eh_frame` splitting test for both riscv32 and riscv64. `main` and `dup` throw exceptions with `.cfi_*` metadata, and the integration checks the same CIE/FDE processing pipeline used on other ELF targets.
