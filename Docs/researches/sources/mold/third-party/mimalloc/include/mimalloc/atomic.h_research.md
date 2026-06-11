# Research: sources/mold/third-party/mimalloc/include/mimalloc/atomic.h

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/mimalloc/include/mimalloc/atomic.h`
Internal portability layer for atomics, yielding, and lightweight locks across C11, C++, MSVC C mode, pthreads, Windows SRW locks, and single-threaded fallbacks. Important symbols/macros are `_Atomic` abstraction, `mi_atomic_*` operations with explicit memory-order wrappers, `mi_atomic_once`, `mi_atomic_guard`, `mi_atomic_yield`, and `mi_lock_*`. Integration role is foundational concurrency infrastructure used throughout allocator internals and stats tracking. Risks are platform subtlety and memory-order correctness, especially in the MSVC plain-C emulation path and in fallback lock implementations.
