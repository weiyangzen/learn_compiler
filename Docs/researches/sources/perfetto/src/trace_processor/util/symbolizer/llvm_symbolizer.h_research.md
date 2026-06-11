# Research: sources/perfetto/src/trace_processor/util/symbolizer/llvm_symbolizer.h

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/llvm_symbolizer.h`
Purpose: declarations for the LLVM dynamic-loader wrapper and batched result view.

Important symbols/configuration: `SymbolizationResultBatch` stores raw pointer/size views into a single flat C-allocated buffer, guarded by `ScopedResultHandle`. `LlvmSymbolizer` keeps a no-op `ScopedLibraryHandle`, a scoped underlying symbolizer, and function pointers to C API entry points.

Dependencies/integration: bridges C and C++ ownership conventions with `base::ScopedResource`.

Risks/study notes: callers must keep `SymbolizationResultBatch` alive while accessing returned frame/error pointers. The “no-op dlclose” policy intentionally leaks the shared object handle.
