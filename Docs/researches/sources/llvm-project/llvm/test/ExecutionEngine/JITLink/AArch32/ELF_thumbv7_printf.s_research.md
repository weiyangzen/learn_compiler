# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_thumbv7_printf.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_thumbv7_printf.s`
Purpose: symbol-table classification test for Thumb entry points and external ARM functions. The main symbol is Thumb `main`, which calls absolute `printf`; integration checks `-show-entry-es` output marks `main` callable with odd address bit and treats `printf` as ready data at an even address. Risk: this is about symbol semantics in JITDylib output, not execution.
