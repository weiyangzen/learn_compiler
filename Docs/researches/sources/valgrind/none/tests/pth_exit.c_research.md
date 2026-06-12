# Research: sources/valgrind/none/tests/pth_exit.c

## Purpose
This test checks process lifetime when the initial thread calls `pthread_exit` while other threads are still running and expected to finish independently.

## Important APIs/data structures
The worker function `th()` sleeps one second and exits with `pthread_exit(0)`. `main()` reuses one `pthread_t a` variable for four `pthread_create` calls.

## Control flow
`main()` creates four detached-by-lifetime but joinable threads without joining them, then calls `pthread_exit(0)` itself. The process should remain alive until the worker threads finish.

## Dependencies
It depends on POSIX thread creation and thread exit semantics plus `sleep`.

## Integration points
The file exercises Valgrind's handling of main-thread exit versus process exit, thread bookkeeping, and cleanup when unjoined joinable threads terminate after the original thread.

## Risks
The reused `pthread_t` prevents joining or inspecting individual workers, intentionally focusing on lifetime semantics. Timing is simple but still relies on thread scheduling.

## Test/build signals
Success is normal process completion after worker sleeps and exits. Early process termination or lingering threads suggest a pthread-exit lifecycle regression.
