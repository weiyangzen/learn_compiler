# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/lseek10.c

## Purpose
This negative test matrix verifies three `lseek(2)` errno cases: `ESPIPE` for a FIFO descriptor, `EINVAL` for an invalid whence value, and `EBADF` for a closed descriptor.

## Important APIs/Data Structures
The key structure is `struct test_case_t`, holding a descriptor selector, whence, description, expected errno, and setup callback. Setup routines create a FIFO with `mknod`, create a regular file, and create then close a file descriptor. `exp_enos` lists `ESPIPE`, `EINVAL`, and `EBADF`.

## Control Flow
Global setup creates a temporary directory and invokes each test case setup. The main loop maps descriptor selectors `1`, `2`, and `3` to `fd1`, `fd2`, and `fd3`, calls `TEST(lseek(fildes, 0, whence))`, and requires `-1`. It logs errno and compares it with the expected value for each matrix row.

## Dependencies
Dependencies include `mknod` FIFO creation, open/close behavior, invalid whence detection, and LTP errno logging. It uses `SEEK_TOP` defined as `10` for the invalid whence case.

## Integration Points
This consolidates several Cygwin `lseek` error mapping paths into one table-driven test.

## Risks
FIFO creation via `mknod` may be environment-sensitive. The source comments include older option text mentioning `-e` rather than the broader standard option set.

## Test/Build Signals
Expected output is three pass messages, one for each expected errno. Build requires `mknod`, file APIs, and LTP harness support.
