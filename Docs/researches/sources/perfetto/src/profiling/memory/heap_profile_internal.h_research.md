# Research: sources/perfetto/src/profiling/memory/heap_profile_internal.h

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/heap_profile_internal.h`
- Purpose: internal C header exposing `AHeapProfile_initSession` to standalone launcher or libc integration code.
- Important symbols: only `AHeapProfile_initSession(malloc_fn, free_fn)`, with nullability annotations and `extern "C"`.
- Dependencies: standard C types and GCC diagnostic shims for `_Nullable/_Nonnull`.
- Integration role: separates the public reporting API from the session-start entrypoint, which is not part of the external public header.
- Risks: callers pass allocator function pointers that become part of `UnhookedAllocator` behavior, so wrong pointers affect client lifetime safety.
- Study notes: very small but important ABI boundary between loader/runtime code and the client API implementation.
