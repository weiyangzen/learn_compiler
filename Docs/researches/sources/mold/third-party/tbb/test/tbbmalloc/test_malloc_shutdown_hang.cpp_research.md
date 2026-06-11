# Research: sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_shutdown_hang.cpp

Source group: `group-007423-1e7f1ffed35a`
Grouped report: `Docs/researches/groups/group-007423-1e7f1ffed35a_research.md`

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_shutdown_hang.cpp`
- Purpose: reproducer for shutdown hangs involving background allocator activity during process exit.
- Important symbols/config: `DOCTEST_CONFIG_IMPLEMENT` provides a custom `main`; `GlobalObject` adds randomized destructor delay; `hangOnExitReproducer()` enqueues allocator-heavy work into a `tbb::task_arena`; `processSpawn()` reruns the test in child processes.
- Dependencies/integration: depends on TBB task scheduling (`global_control`, `task_arena`) and scalable allocator API. The parent process runs the child test 100 times to increase reproduction probability for nondeterministic exit races.
- Risks: intentionally probabilistic and platform-conditional. Success mostly means “did not hang”; failure modes may be silent stalls rather than assertion failures.
- Study notes: this is a lifecycle/concurrency stress test, not a functional allocator test. The separate child process is essential because the bug manifests at process teardown.
