# Research: sources/llvm-project/llvm/tools/llvm-dwarfutil/Options.h

Source group: `group-007201-b776dc06ead5`
Grouped report: `Docs/researches/groups/group-007201-b776dc06ead5_research.md`

## `sources/llvm-project/llvm/tools/llvm-dwarfutil/Options.h`
- Purpose: defines the normalized runtime options struct and enums for `llvm-dwarfutil`.
- Important symbols: `TombstoneKind`, `DwarfUtilAccelKind`, and `Options` fields controlling GC, ODR dedup, separate debug file emission, threading, verification, linker choice, and accelerator rebuilds; `getSeparateDebugFileName()` appends `.debug`.
- Dependencies/integration: parsed in `llvm-dwarfutil.cpp`, consumed by `DebugInfoLinker.cpp`.
- Risks/study notes: output naming policy is fixed to `OutputFileName + ".debug"`; defaults favor GC enabled, ODR dedup enabled, and no accelerator rebuild.
