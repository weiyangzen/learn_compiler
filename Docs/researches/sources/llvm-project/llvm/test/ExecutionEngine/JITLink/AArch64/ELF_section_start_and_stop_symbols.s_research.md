# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_section_start_and_stop_symbols.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_section_start_and_stop_symbols.s`
Purpose: tests ELF auto-generated `__start_<section>` / `__stop_<section>` symbol handling. The custom section object `x` is bracketed by global pointers `y` and `z`, and `jitlink-check` asserts stop-start distance equals 4 bytes. Integration role: verifies linker-synthesized section boundary symbols resolve inside JITLink.
