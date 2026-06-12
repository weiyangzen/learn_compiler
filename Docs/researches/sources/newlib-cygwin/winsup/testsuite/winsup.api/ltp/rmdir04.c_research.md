# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/rmdir04.c

## Purpose
Provides a simple positive `rmdir(2)` smoke test against a newly created temporary directory.

## Important APIs/Data Structures
Uses `fname[255]`, `exp_enos[]`, `TEST(rmdir(fname))`, and the LTP standard loop and cleanup macros.

## Control Flow
`setup()` creates a temporary directory and names a child directory. Each loop creates the child with `mkdir()`, calls `rmdir()`, and reports pass on a nonnegative return.

## Dependencies
Depends on `mkdir`, `rmdir`, `getpid`, temporary-directory management, signals, and LTP headers.

## Integration Points
Complements `rmdir01.c` with the older SGI phase-one syscall pattern in the winsup LTP tests.

## Risks
The functional test does not stat the directory after removal. A failed `rmdir()` leaves the child directory for cleanup through `tst_rmdir()`.

## Test/Build Signals
Pass output reports `rmdir(<dir>) returned 0`. Build requires directory creation/removal APIs.
