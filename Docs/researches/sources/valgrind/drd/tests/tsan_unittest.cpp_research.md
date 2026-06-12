# Research: sources/valgrind/drd/tests/tsan_unittest.cpp

## Purpose
This file is a large ThreadSanitizer-style race-detection test suite adapted for Valgrind DRD/Helgrind-style execution. It defines hundreds of small, registered test cases that exercise true positives, true negatives, expected false positives/negatives, race demos, stability tests, memory-usage probes, and performance benchmarks for thread synchronization and annotation behavior.

## Important APIs/data structures
The test harness uses `THREAD_WRAPPERS` as the required portability layer for `MyThread`, `ThreadPool`, `Mutex`, `CondVar`, `Barrier`, `ProducerConsumerQueue`, `BlockingCounter`, and related synchronization helpers. `Test` stores a function pointer plus `TEST_FLAG` bits, while `TheMapOfTests` maps numeric ids to registered tests. `TestAdder`, `REGISTER_TEST`, and `REGISTER_TEST2` provide static registration.

Annotation APIs are central: `ANNOTATE_EXPECT_RACE`, `ANNOTATE_TRACE_MEMORY`, `ANNOTATE_CONDVAR_SIGNAL`, `ANNOTATE_CONDVAR_WAIT`, `ANNOTATE_CONDVAR_LOCK_WAIT`, `ANNOTATE_HAPPENS_BEFORE`, `ANNOTATE_HAPPENS_AFTER`, `ANNOTATE_BENIGN_RACE`, `ANNOTATE_IGNORE_READS_*`, `ANNOTATE_IGNORE_WRITES_*`, `ANNOTATE_MUTEX_IS_USED_AS_CONDVAR`, `ANNOTATE_PUBLISH_MEMORY_RANGE`, `ANNOTATE_UNPUBLISH_MEMORY_RANGE`, and `ANNOTATE_PCQ_*`. Local helpers include `MyThreadArray`, predicates such as `ArgIsOne`, and reusable classes such as `RefCountedClass`, `AtomicRefCountedClass`, and `FifoMessageQueue`.

## Control flow
Static initialization registers each namespace-local `Run()` function in `TheMapOfTests`. `main()` prints mode flags, then either runs performance tests for `benchmark`, race demos for `demo`, explicit numeric tests from command-line arguments, or the default feature/stability subset. Default execution skips `EXCLUDE_FROM_ALL`, `RACE_DEMO`, and annotation-required tests unless `DRT_ALLOW_ANNOTATIONS` is present.

Individual tests create controlled interleavings through thread starts, joins, sleeps, condition variables, lock predicates, producer/consumer queues, barriers, reference counting, memory publishing, allocation APIs, TLS, stack-local data, file-system operations, and STL containers. Many tests intentionally annotate expected races so a detector can distinguish intentional positive coverage from unexpected reports.

## Dependencies
The file depends on the `THREAD_WRAPPERS` include to provide all threading primitives and the dynamic annotation surface. It also depends on C/C++ runtime headers for containers, strings, timing, allocation, directory/file APIs, `mmap`, and platform details. The test semantics rely on detector support for dynamic annotations; when annotations are absent some macros are defined as no-ops, but many tests are gated with `NEEDS_ANNOTATIONS`.

## Integration points
This suite integrates with DRD/Helgrind test execution as a parameterized executable: test runners can invoke all default tests, specific ids, `benchmark`, or `demo`. It is a compatibility corpus for detector behavior across synchronization wrappers and annotation implementations. Environment variables such as `TSAN_FAST_MODE`, `DRT_ALLOW_ANNOTATIONS`, and machine-specific `MSM_*` flags change which expected-race annotations are active.

## Risks
Many tests use sleeps or timed waits to encourage specific schedules, so results can be timing-sensitive. The suite encodes historical detector behavior, including deliberate false-positive/false-negative classifications, so changing detector semantics may require updating expectations rather than only fixing code. Static registration depends on unique numeric ids and namespace names; renumbering or changing existing tests can break external expectations. Annotation-disabled builds can silently skip important coverage unless the runner sets the right environment.

## Test/build signals
Build success depends on a valid `THREAD_WRAPPERS` implementation and annotation headers. Runtime signal comes from stderr output, expected-race annotations, and detector reports for the chosen test ids. Performance and memory tests emit timings/stats when selected, while default runs are intended to exercise a broad non-demo subset without requiring annotation-only cases unless explicitly enabled.
