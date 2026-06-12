# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/fchdir02.c

## Purpose

This negative `fchdir(2)` test verifies that using an invalid descriptor fails with `EBADF`.

## Important APIs/Data Structures

The test uses constant `bad_fd = -5`, `fchdir`, `TEST`, `TEST_ERRNO`, `TEST_EXP_ENOS`, and LTP setup/cleanup. `exp_enos` contains numeric `9`, corresponding to `EBADF`.

## Control Flow

`setup` installs signal cleanup, enters a temporary directory, and registers expected errno values. Each loop calls `TEST(fchdir(bad_fd))`, requires a `-1` return, logs errno, and passes only for `EBADF`.

## Dependencies

It depends on descriptor validation, `EBADF` value mapping, and the LTP harness. The temporary directory is used for standard isolation.

## Integration Points

This probes the winsup `fchdir` error path for invalid descriptor inputs.

## Risks

Using literal `9` in `exp_enos` is less clear and less portable than using `EBADF`. The test covers only one bad descriptor and does not check non-directory descriptors.

## Test/Build Signals

Passing output is the expected `EBADF` failure. Any success return or alternate errno indicates invalid descriptor handling changed.
