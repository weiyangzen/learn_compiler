# Research: sources/mold/third-party/mimalloc/include/mimalloc/track.h

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/mimalloc/include/mimalloc/track.h`
Instrumentation abstraction for Valgrind, ASan, ETW, or no-op builds. Important configuration comes from `MI_TRACK_VALGRIND`, `MI_TRACK_ASAN`, `MI_TRACK_ETW`, `MI_PADDING`, and macros like `mi_track_malloc_size`, `mi_track_free_size`, `mi_track_mem_defined`, `mi_track_mem_noaccess`, plus fallback defaults. Integration role is to let allocator code annotate allocation/free and shadow-memory state without embedding tool-specific logic everywhere. Risks are build-configuration sensitivity and correctness dependence: wrong tracking/padding assumptions can produce false positives or hide memory bugs.
