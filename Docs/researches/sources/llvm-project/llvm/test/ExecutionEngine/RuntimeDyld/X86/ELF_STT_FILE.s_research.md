# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_STT_FILE.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_STT_FILE.s`
Purpose: verifies RTDyldELF ignores `STT_FILE` symbols even when real global symbols share those names (`foo.c`, `bar.c`). `_main` references both via `@GOTPCREL`. Integration role: symbol-table classification correctness and collision avoidance. Risk: no explicit checks beyond non-crash/success.
