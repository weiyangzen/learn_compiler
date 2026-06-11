# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.threads.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.threads.cpp`
- Purpose: POSIX/Win32 pthread backend with dynamic row-chunk self-scheduling.
- Key symbols: `schedule_thread_work`, `sched_nexty`, env vars `THR_NUM_THREADS` and `THR_GRAINSIZE`, `get_num_cpus()`.
- Dependencies/integration: Uses platform threads, mutexes, `drawing_area`, and the shared render kernel.
- Risks/study notes: Work scheduling is hand-rolled and protected by `MyMutex3`; anti-aliasing still serializes on a mutex around `rand()`; thread function signatures are cast unsafely to `pthread_create` expectations.
