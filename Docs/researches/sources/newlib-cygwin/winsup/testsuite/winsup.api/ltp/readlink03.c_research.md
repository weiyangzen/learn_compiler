# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/readlink03.c

## Purpose
Tests `readlink()` negative cases and expected errno values for access denial, invalid buffer size or non-symlink input, overlong path, and empty pathname.

## Important APIs/Data Structures
Uses `struct test_case_t` with `link`, `desc`, `exp_errno`, `buf_siz`, and `setupfunc`. `Test_cases[]` is conditional for Cygwin: the `EACCES` case is skipped and the non-symlink `EINVAL` case uses `setup2()`.

## Control Flow
`setup()` requires non-root execution, creates a temporary directory, and invokes each test-case setup. The loop adjusts buffer size, calls `readlink()`, expects `-1`, logs errno, and compares `TEST_ERRNO` to the table entry.

## Dependencies
Depends on `mkdir`, `open`, `close`, `symlink`, `chmod`, `readlink`, `PATH_MAX`, `geteuid`, temporary directories, and LTP helpers.

## Integration Points
This is the main errno-focused `readlink()` test for the winsup LTP API group, with explicit Cygwin conditional behavior in the table.

## Risks
Permission semantics differ for root and across filesystems, hence the non-root guard and Cygwin exclusions. Cleanup unconditionally chmods `DIR_TEMP`, which is safe only when that directory was created on the active platform path.

## Test/Build Signals
Expected pass messages report each scenario returning its expected errno. Build requires `PATH_MAX`, symlink support, and permission-changing APIs.
