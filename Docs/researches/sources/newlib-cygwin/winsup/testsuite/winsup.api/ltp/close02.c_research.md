# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/close02.c

## Purpose

This negative `close(2)` test verifies that closing file descriptor `-1` fails with `EBADF`.

## Important APIs/Data Structures

The test uses `close`, `TEST`, `TEST_RETURN`, `TEST_ERRNO`, `TEST_EXP_ENOS`, and `TEST_ERROR_LOG`. `exp_enos` contains `EBADF`.

## Control Flow

After option parsing and setup, each loop calls `TEST(close(-1))`. A non-`-1` return is a failure. On failure return, it logs errno and passes only when `TEST_ERRNO == EBADF`.

## Dependencies

It depends only on the LTP harness, errno support, and standard file-descriptor validation. No temporary directory or external file is needed.

## Integration Points

This is the narrow winsup regression check for invalid-descriptor handling in the `close` syscall wrapper.

## Risks

The diagnostic prints `errno` instead of `TEST_ERRNO` in one failure message, which can misreport if errno changes after the macro. It exercises only one invalid descriptor value.

## Test/Build Signals

Passing behavior is `close(-1) == -1` with `EBADF`. Any success return or different errno indicates descriptor validation or errno mapping regression.
