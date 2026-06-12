# Research: sources/valgrind/callgrind/tests/threads.c

## Purpose
`threads.c` is a simple pthread workload used to test Callgrind's multi-thread handling. It starts four threads that repeatedly read a shared array, stores each thread's sum, and delays thread exit to reduce thread-id reuse during the test.

## Important APIs/Data Structures
- Global `double a[1000]` is initialized once and read by all workers.
- `init()` fills `a` with increasing values.
- `th(void *v)` computes a local sum across `a` inside nested loops, writes the result through the supplied pointer, sleeps for one second, and returns.
- `main()` creates four `pthread_t` workers, passes each a distinct `sum[i]` slot, and joins all threads.
- The file uses `pthread_create()`, `pthread_join()`, and `sleep()`.

## Control Flow
`main()` initializes the shared input array, creates four worker threads, then joins them in creation order. Each worker performs the same read-only loop over `a`, writes its result to the caller-provided `double`, sleeps briefly so all threads coexist long enough for Callgrind to observe separate thread states, and exits.

## Dependencies
The test depends on pthreads and unistd sleep support. Its Makefile target links `-lpthread`. It depends on Callgrind's Valgrind thread callbacks and per-thread accounting in `threads.c`, but the test source itself does not include Callgrind headers or issue client requests.

## Integration Points
- `threads.vgtest` and `threads-use.vgtest` run this binary under Callgrind.
- The workload exercises `CLG_(run_thread)()`, `CLG_(switch_thread)()`, per-thread call stacks, per-thread BBCC/JCC hashes, and optional separate-thread output behavior.
- The one-second sleep supports test stability by reducing fast completion and TID reuse before all threads have been created.

## Risks
The sleep makes timing less brittle but still depends on scheduler behavior. Very aggressive compiler optimization could alter the loop, though writing `sum` through the argument helps keep work observable. If pthread linkage or Valgrind thread tracking differs by platform, the test may fail before reaching Callgrind-specific assertions. Shared read-only data avoids data races; only distinct `sum[i]` slots are written.

## Test/Build Signals
Successful build requires pthread headers and linking with `-lpthread`. Runtime signals are clean creation/join of four threads under Valgrind, stable normalized stderr for thread-related Callgrind output, no lost or reused thread state in `threads` tests, and no crashes in cache-use mode when multiple threads update profiling state cooperatively.
