# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/fcntl02.c

## Purpose

This `fcntl(2)` smoke test verifies that `fcntl(fd, F_DUPFD, 0)` can duplicate an open regular-file descriptor.

## Important APIs/Data Structures

The test uses `open`, `fcntl`, `F_DUPFD`, `close`, `TEST`, `TEST_EXP_ENOS`, and LTP temp-directory helpers. `fname` and `fd` store the test file and original descriptor.

## Control Flow

`setup` creates a temp directory, builds `tfile_<pid>`, and opens it. Each loop calls `TEST(fcntl(fd, F_DUPFD, 0))`, reports pass for a non-negative duplicate descriptor, and closes the duplicate. Cleanup closes the original descriptor.

## Dependencies

It depends on regular-file descriptors, the `F_DUPFD` command, and descriptor allocation. It includes file-control, stat, errno, string, signal, and LTP headers.

## Integration Points

This checks Cygwin's `fcntl` descriptor duplication path, overlapping with but distinct from `dup(2)` coverage.

## Risks

The test does not verify that the duplicate descriptor is at least the requested minimum or shares expected file status. Cleanup warnings can occur if descriptor state changes unexpectedly.

## Test/Build Signals

Passing output is a non-negative `fcntl` return and successful close of that duplicate. `-1` with any errno is a failure for this success-path smoke test.
