# Research: sources/llvm-project/openmp/tools/multiplex/tests/ompt-signal.h

## Purpose
This header provides tiny synchronization helpers used by OMPT multiplex tests to force predictable scheduling between OpenMP threads.

## Important APIs/data structures
It defines `OMPT_SIGNAL(s)` and `OMPT_WAIT(s, v)` macros over `ompt_signal(int *)` and `ompt_wait(int *, int)`. The shared state is an integer condition variable controlled with OpenMP atomics.

## Control flow
`ompt_signal` atomically increments the shared integer. `ompt_wait` repeatedly sleeps for 10 microseconds, atomically reads the integer, and exits once the value reaches the requested threshold.

## Dependencies
It includes `unistd.h` for `usleep` and relies on the including source being compiled with OpenMP support because the functions contain `#pragma omp atomic`.

## Integration points
The test applications include this header to coordinate a task-running thread and a waiting worker. That makes callback ordering more stable for FileCheck patterns.

## Risks
The wait loop is a polling synchronization primitive, so it can add timing sensitivity or latency. It is POSIX-specific through `unistd.h` and `usleep`, which matters for non-POSIX hosts.

## Test/build signals
The expected signal is stable test output: the worker thread waits until the explicit task has called `omp_control_tool` and signaled completion.
