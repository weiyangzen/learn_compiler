# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_STT_GNU_IFUNC.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_STT_GNU_IFUNC.s`
Purpose: end-to-end RuntimeDyld test for ELF `STT_GNU_IFUNC` on x86_64 Linux, exercising execution and relocation verification. Important symbols are split across embedded `test_runner.s` and `func_defs.s`: `_main`, `local_real_func`, `local_indirect_func_resolver`, `indirect_func`, `normal_func`, and `ifunc_resolver`; `.type ... @gnu_indirect_function` plus `.set` model GNU IFUNC aliases, and `rtdyld-check` compares `lea`-derived addresses to ensure stable target identity. Dependencies/integration: `split-file`, `llvm-mc`, and `llvm-rtdyld` with both `-verify` and `-execute`; this sits in RuntimeDyld’s ABI-sensitive ELF relocation coverage. Risks/study notes: covers local vs external IFUNC and PLT calls well, but comments contain typos and one stale value note (`normal_func` comment says `0x23`, code returns `0x34`).
