# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/lseek05.c

## Purpose
This negative test verifies that seeking on an anonymous pipe fails with `ESPIPE`.

## Important APIs/Data Structures
The test uses `pipe`, `lseek`, `close`, and LTP harness macros. `Fd` stores the read end of the pipe.

## Control Flow
Setup creates a temporary directory, creates an anonymous pipe, and stores `fds[0]` in `Fd`. Each loop calls `TEST(lseek(Fd, 1, SEEK_SET))`. Functional mode requires `TEST_RETURN == -1` and `TEST_ERRNO == ESPIPE`; success is reported as failure.

## Dependencies
Dependencies are POSIX pipe support and Cygwin's nonseekable descriptor behavior. The temporary directory is template setup and not directly needed by the pipe syscall.

## Integration Points
This test exercises the file descriptor type checks in Cygwin's `lseek` implementation for pipe handles.

## Risks
Only the read end is closed in cleanup; the write end from `pipe(fds)` is not retained or closed explicitly. The wrong-errno diagnostic again passes `EINVAL` as the expected numeric value despite expecting `ESPIPE`.

## Test/Build Signals
Expected pass reports `lseek(pipefd, 1, SEEK_SET)` failed with `ESPIPE`. Build requires pipe and LTP support.
