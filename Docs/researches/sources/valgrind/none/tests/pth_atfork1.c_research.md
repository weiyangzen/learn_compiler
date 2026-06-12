# Research: sources/valgrind/none/tests/pth_atfork1.c

## Purpose
This test verifies `pthread_atfork` callbacks in a multi-threaded process. It checks that prepare and parent callbacks run in the parent and prepare and child callbacks run in the child.

## Important APIs/data structures
`var` stores callback bits: `PREPARE_BIT`, `PARENT_BIT`, and `CHILD_BIT`. The callbacks `prepare`, `parent`, and `child` OR their bits into `var`. `error()` reports failures and exits.

## Control flow
`main()` registers atfork callbacks, starts `thread()`, joins it, and expects a zero status. `thread()` forks. The child exits with success only if `var` contains prepare plus child bits. The parent waits and then checks prepare plus parent bits.

## Dependencies
It depends on POSIX threads, `pthread_atfork`, `fork`, `waitpid`, and process exit-status macros.

## Integration points
The file probes Valgrind's handling of fork from a non-main thread, atfork callback ordering, and parent/child state separation after fork.

## Risks
The global `var` is intentionally inherited across fork; incorrect callback order or shared-state modeling changes output. The test assumes no unrelated atfork handlers interfere with the bit pattern.

## Test/build signals
Success prints `all ok` and exits `0`. Failures report callback, fork, wait, child termination, or join-status problems.
