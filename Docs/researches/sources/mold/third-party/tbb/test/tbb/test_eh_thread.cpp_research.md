# Research: sources/mold/third-party/tbb/test/tbb/test_eh_thread.cpp

Source group: `group-007418-ce7012d2ae30`
Grouped report: `Docs/researches/groups/group-007418-ce7012d2ae30_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_eh_thread.cpp`
- **Purpose:** Verifies that TBB throws during initialization when OS thread creation is impossible because the process/thread limit is reduced.
- **Important symbols/config:** `limitThreads()` and `getThreadLimit()` manipulate `RLIMIT_NPROC`; the local `Thread` wrapper uses `pthread_create` with a reduced stack size to probe whether the limit is actually effective. The test case is `"Too many threads"`.
- **Dependencies:** POSIX-only APIs (`getrlimit`, `setrlimit`, `pthread_*`), TBB `parallel_for` as the trigger for worker creation, and `utils::get_platform_max_threads()` to skip unsupported environments.
- **Integration role:** Resource-failure regression for scheduler startup, separate from algorithm correctness. It checks that thread-creation failure surfaces as a C++ exception with a non-null description.
- **Risks:** Disabled on Windows and Android, and skipped when exceptions are off. The test explicitly warns and exits if `setrlimit` appears ineffective, so it may not exercise the failure path on some systems/containers. It also avoids extra allocations in the failure path because memory pressure is plausible.
- **Study notes:** The test assumes `parallel_for(0, 2, ...)` is enough to force worker initialization. It is intentionally narrow: no cancellation logic, just startup error propagation.
