# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/lseek02.c

## Purpose
This negative test verifies that `lseek(-1, 1, SEEK_SET)` fails with `EBADF`.

## Important APIs/Data Structures
The file uses `lseek`, `parse_opts`, `TEST`, and LTP result macros. It declares unused file-name and whence globals from the broader test template, but the active test is a single invalid file descriptor case.

## Control Flow
Setup installs signal handling, creates a temporary directory, and honors pause options. Each loop iteration calls `TEST(lseek(-1, 1, SEEK_SET))`. Functional mode requires `TEST_RETURN == -1` and `TEST_ERRNO == EBADF`; a successful return is a failure.

## Dependencies
Dependencies are LTP headers and POSIX `lseek` errno behavior. The temporary directory is not needed for the active syscall but is created by the standard template.

## Integration Points
This test validates Cygwin's file descriptor validation in the `lseek` path.

## Risks
The `exp_enos` array is `{0, 0}` rather than listing `EBADF`, so harness-level expected errno metadata is less informative than the explicit check.

## Test/Build Signals
Expected pass reports `lseek(-1, 1, SEEK_SET)` failed with `EBADF`. Build requires `lseek` and LTP macro declarations.
