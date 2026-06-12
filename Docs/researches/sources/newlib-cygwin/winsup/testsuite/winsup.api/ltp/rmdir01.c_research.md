# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/rmdir01.c

## Purpose
Verifies basic `rmdir()` success by creating a directory, removing it, and checking it no longer exists.

## Important APIs/Data Structures
Uses `tstdir[100]`, `PERMS=0777`, local `struct stat buf`, and LTP `TEST(rmdir(tstdir))`.

## Control Flow
`setup()` creates an isolated temporary directory and chooses a per-process test directory name. Each loop creates that directory, calls `rmdir()`, and in functional mode uses `stat()` to ensure the directory has been removed.

## Dependencies
Depends on `mkdir`, `rmdir`, `stat`, `getpid`, temporary-directory cleanup, and LTP harness macros.

## Integration Points
Basic directory removal coverage in the winsup LTP API set.

## Risks
If a previous failed iteration leaves the directory behind, the next `mkdir()` breaks the test. The `stat()` check treats any `stat` failure as removal, without checking `errno == ENOENT`.

## Test/Build Signals
Expected pass output is `directory has been removed`. Build requires `sys/stat.h` and directory syscall support.
