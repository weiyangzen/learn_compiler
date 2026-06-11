# Research: sources/perfetto/src/kallsyms/lazy_kernel_symbolizer.h

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/kallsyms/lazy_kernel_symbolizer.h`
Purpose: declaration of the lazy/shared symbolizer wrapper. It exposes lifecycle control without forcing eager parse cost.

Important symbols: `GetOrCreateKernelSymbolMap`, `is_valid`, `Destroy`, and test hook `CanReadKernelSymbolAddresses`. Integration role: cheap shared object passed around to multiple readers that may need one common symbol map. Study note: thread-affinity is explicit; callers should not assume cross-thread safety.
