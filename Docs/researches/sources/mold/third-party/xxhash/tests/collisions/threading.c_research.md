# Research: sources/mold/third-party/xxhash/tests/collisions/threading.c

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/collisions/threading.c`
Purpose: Windows-only pthread wrapper implementation used by the pool when `POOL_MT` is enabled on `_WIN32`. Important symbols: `ZSTD_pthread_create()` and `ZSTD_pthread_join()` built on `_beginthreadex` and `WaitForSingleObject`; `worker()` adapts function signature. Dependencies: `threading.h`, Windows process/thread APIs. Integration role: keeps the thread pool portable without depending on native pthreads on Windows. Risks/study notes: only active on Windows; other platforms rely on macros in the header.
