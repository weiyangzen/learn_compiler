# Research: sources/valgrind/none/tests/pselect_sigmask_null.c

## Purpose
This minimal regression test covers Valgrind bug 364413: `pselect` must accept a `NULL` sigmask without attempting to copy or adjust it.

## Important APIs/data structures
The only state is a `struct timespec timeout` initialized to one second. The test calls `pselect(0, 0, 0, 0, &timeout, 0)`.

## Control flow
`main()` invokes `pselect` and switches on the return value. Timeout `0` is success, `-1` prints `perror` and exits `1`, and any other value aborts because no descriptors were supplied.

## Dependencies
It depends on POSIX `pselect`, C library diagnostics, and `abort`. No pthread or signal setup is required.

## Integration points
The file exercises Valgrind's syscall argument handling for an optional pointer. It complements the alarm-based `pselect` mask tests by focusing on a valid `NULL` mask.

## Risks
The test can take about one second due to the timeout. Platforms with unusual `pselect` semantics or missing `pselect` support may need harness filtering.

## Test/build signals
Expected behavior is a clean timeout and exit `0`. `EFAULT` or abort indicates the wrapper treated a `NULL` sigmask as an invalid pointer or produced impossible readiness.
