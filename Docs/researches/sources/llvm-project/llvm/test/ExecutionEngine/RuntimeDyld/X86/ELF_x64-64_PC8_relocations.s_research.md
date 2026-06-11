# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_x64-64_PC8_relocations.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_x64-64_PC8_relocations.s`
Purpose: verifies `R_X86_64_PC8` relocation handling for short PC-relative branches. Symbols are `bar` and `baz`, with `jrcxz bar` in `.text.baz` forcing the relocation and two `llvm-rtdyld -map-section` invocations checking both section orderings. Dependencies/integration: assembled with `llvm-mc`, loaded by `llvm-rtdyld` under Linux ELF. Risks/study notes: minimal code means it isolates relocation math cleanly; the important detail is that swapped mappings should still relocate correctly.
