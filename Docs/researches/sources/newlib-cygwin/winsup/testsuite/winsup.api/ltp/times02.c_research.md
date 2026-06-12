# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/times02.c

## Purpose
`times02.c` is a negative test for `times(2)`. It passes an invalid `struct tms *` address and expects `EFAULT`.

## Important APIs/Data Structures
The central call is `TEST(times((void *)-1))`. `exp_enos` declares `EFAULT`. The file uses LTP signal setup, expected-errno registration, looping, and cleanup.

## Control Flow
`main()` parses options, runs `setup()`, then loops. Each iteration calls `times()` with `(void *)-1`; a `-1` return is considered correct only when `errno == EFAULT`, otherwise it fails. A non-error return is a failure because the syscall should reject the address.

## Dependencies
The test depends on kernel/runtime handling of invalid user pointers, `<sys/times.h>`, and LTP harness macros. It uses `errno` directly in the comparison after `TEST()`.

## Integration Points
`TCID = "times02"` and `TST_TOTAL = 1` identify this as the error-path counterpart to `times01.c`.

## Risks
Invalid pointer behavior can be platform-sensitive; some compatibility layers may signal or sanitize differently. The code compares `errno` rather than `TEST_ERRNO`, so any harness side effect between `TEST()` and the comparison would matter, though the current path is direct.

## Test/Build Signals
Passing output is `Received EFAULT as expected`. Build requires `EFAULT`, `times()`, and LTP headers.
