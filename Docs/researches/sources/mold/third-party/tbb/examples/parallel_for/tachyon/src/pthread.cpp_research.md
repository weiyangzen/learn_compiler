# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/pthread.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/pthread.cpp`
Windows emulation layer compiled only with `EMULATE_PTHREADS`. Implements `pthread_create/join/exit` via Win32 threads and mutex operations via `CRITICAL_SECTION`. Depends on `pthread_w.hpp` and Windows APIs. Risks: attributes are ignored, mutex destroy is a no-op, return-value transport narrows through `DWORD`, and behavior is only a compatibility subset.
