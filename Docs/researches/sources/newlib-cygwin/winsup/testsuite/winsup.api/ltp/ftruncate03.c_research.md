# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/ftruncate03.c

## Purpose

`ftruncate03.c` verifies negative `ftruncate(2)` behavior. It expects `EINVAL` for a negative length and `EBADF` for an invalid closed descriptor.

## Important APIs/Data Structures

- `TCID="ftruncate03"` and `TST_TOTAL=2`.
- `exp_enos[]={EINVAL, EBADF, 0}`.
- `struct test_case_t` holds descriptor selector, description, expected errno, length, and setup function.
- `setup1()` opens `TEST_FILE1` write-only for the negative-length case.
- `setup2()` opens, fills, and closes `TEST_FILE2` for the bad-descriptor case.

## Control Flow

Global setup installs signal handling, rejects root, creates a temp directory, and runs each case setup. The main loop walks `Test_cases[]`, maps selector `1` to `fd1` and selector `2` to the closed `fd2`, then calls `ftruncate(fildes, trunc_len)`. A `-1` return with the expected errno passes; wrong errno or unexpected success fails. Cleanup closes `fd1`, removes temporary files, and exits.

## Dependencies

The test depends on errno correctness for `ftruncate`, descriptor invalidation after `close`, negative-length validation, file creation/writing, and the LTP harness.

## Integration Points

It complements the positive truncation tests by covering Cygwin error propagation for invalid arguments and invalid descriptors.

## Risks

The comments for setup functions mention `chmod`, an inherited typo that can mislead readers. The root check is conservative and may skip valid runtime configurations. Descriptor reuse would invalidate the `EBADF` case if new opens occurred after `fd2` was closed, though none do before the test.

## Test/Build Signals

Pass requires `EINVAL` for length `-1` and `EBADF` for the closed descriptor. `TEST_EXP_ENOS` configures errno logging for those values. Build requires `ftruncate`, `EINVAL`, `EBADF`, and LTP headers.
