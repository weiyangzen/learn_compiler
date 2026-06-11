# Research: sources/mold/third-party/tbb/src/tbbmalloc_proxy/function_replacement.cpp

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc_proxy/function_replacement.cpp`
Purpose: Windows-only runtime patcher that replaces CRT allocator entry points by rewriting function prologues with trampolines. Important symbols: logging namespace `Log`, `MemoryProvider`, `CheckOpcodes`, `InsertTrampoline32/64`, `ReplaceFunctionA/W`, `IsPrologueKnown`, and exported `TBB_malloc_replacement_log`. Dependencies: Windows VM/protection APIs, opcode dictionaries supplied by `proxy.cpp`, TBB assert infrastructure, and `function_replacement.h`. Integration role: supports `tbbmalloc_proxy` on Windows where ELF-style symbol interposition is unavailable. Risks/study notes: heavily dependent on known byte-patterns and CRT versions; code pages are made writable/executable; static caches are minimally synchronized; trampoline pages are intentionally leaked for process lifetime; failure modes can abort because partial replacement is unsafe.
