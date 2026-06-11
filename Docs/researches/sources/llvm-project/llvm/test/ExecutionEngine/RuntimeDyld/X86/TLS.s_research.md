# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/TLS.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/TLS.s`
Purpose: execution test for many x86_64 ELF TLS models under RuntimeDyld. Important symbols are `_main`, local `.tdata` objects `tls_foo`/`tls_bar`, external `external_tls_var`, and calls to `__tls_get_addr`; the code checks Local Exec, Initial Exec, Local Dynamic, and Global Dynamic in small and large code models, returning distinct failure codes. Dependencies/integration: `split-file`, `llvm-mc`, and `llvm-rtdyld -execute` on Linux. Risks/study notes: strong integration coverage for TLS relocation lowering; `_GLOBAL_OFFSET_TABLE_` and `@pltoff` usage show how large-model TLS access is encoded.
