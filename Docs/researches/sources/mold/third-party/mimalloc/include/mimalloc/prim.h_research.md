# Research: sources/mold/third-party/mimalloc/include/mimalloc/prim.h

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/mimalloc/include/mimalloc/prim.h`
Specification header for platform primitive backends plus fast TLS/thread-ID accessors used on hot paths. Important parts are the OS primitive API (`_mi_prim_alloc/free/commit/decommit/reset/protect`, huge-page, NUMA, clock, process info, randomness, thread hooks), TLS-slot machinery, `_mi_prim_thread_id`, and `mi_prim_get_default_heap` with platform-specific override-safe implementations. Integration role is to isolate OS/libc/runtime differences so higher allocator layers can stay portable. Risks are platform fragility and recursion hazards: this code explicitly works around loader/TLS behavior on macOS, OpenBSD, Android, Windows fixed TLS, and override builds.
