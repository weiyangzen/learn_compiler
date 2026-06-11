# Research: sources/llvm-project/llvm/tools/llvm-rtdyld/llvm-rtdyld.cpp

Source group: `group-007217-1b822b57676c`
Grouped report: `Docs/researches/groups/group-007217-1b822b57676c_research.md`

## `sources/llvm-project/llvm/tools/llvm-rtdyld/llvm-rtdyld.cpp`
- Large test harness for `RuntimeDyld`/MCJIT flows. Supports executing linked code, printing line info, and verification against checker expressions, with extensive command-line control for dylibs, triples, section mapping, dummy externs, and preallocated memory.
- Important symbols: `TrivialMemoryManager`, `printLineInfoForInput`, `executeInput`, `linkAndVerify`, section-remapping helpers, and `RuntimeDyldChecker` integration. Dependencies span object parsing, DWARF, MC disassembly, symbol-size computation, target registry, and timers. Risks/study notes: TLS support is a narrow Linux/x86_64 single-thread workaround with only 16 bytes of static storage; `getPointerToNamedFunction` is intentionally null; manual memory mapping/protection is test-oriented, not production-grade; verification mode depends on synthetic target-address remapping and can diverge from real runtime layout.
