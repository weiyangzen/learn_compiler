# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/Inputs/ELF_STT_FILE_GLOBAL.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/Inputs/ELF_STT_FILE_GLOBAL.s`
Purpose: companion input for symbol-table edge cases, creating a global symbol named `foo.c`. Dependencies/integration: intended to contrast with true `.file` metadata in another test. Risks/study notes: tiny but ABI-relevant because it checks that a dot-containing global is not conflated with file symbols.
