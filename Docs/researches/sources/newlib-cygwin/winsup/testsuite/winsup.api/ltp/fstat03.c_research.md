# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/fstat03.c

## Purpose

`fstat03.c` validates the error path for `fstat(2)` on an invalid file descriptor. It expects `fstat` to fail with `EBADF` after the descriptor has been closed.

## Important APIs/Data Structures

- `TCID="fstat03"` and `TST_TOTAL=1`.
- `exp_enos[]={EBADF, 0}` registers the expected errno.
- Global `fildes` is opened during setup and then closed before the test.
- Main syscall: `fstat(fildes, &stat_buf)`.

## Control Flow

The program parses options, calls setup, and registers `EBADF` as expected. Setup installs signal handling, enters a temp directory, creates `TEST_FILE`, and immediately closes its descriptor. During each loop iteration, the test calls `fstat` with the stale descriptor. A return of `-1` with `TEST_ERRNO == EBADF` passes; any other errno or a successful return fails. Cleanup removes the temp directory and exits.

## Dependencies

The test depends on descriptor invalidation after `close`, errno propagation from `fstat`, `TEST_ERROR_LOG`, and LTP temporary-directory cleanup.

## Integration Points

It is the negative counterpart to `fstat01.c`/`fstat02.c`, ensuring Cygwin reports POSIX-style `EBADF` for invalid descriptor metadata requests.

## Risks

Descriptor reuse could invalidate the test if another operation reopens the same numeric fd between setup close and test call, though this test performs no such open. The test claims non-root execution in comments but does not explicitly reject root.

## Test/Build Signals

Runtime pass requires `TEST_RETURN == -1` and `TEST_ERRNO == EBADF`. A nonnegative return is a strong descriptor-lifetime bug signal. Build requires `EBADF`, `fstat`, and the LTP harness.
