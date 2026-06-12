# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/readlink02.c

## Purpose
Provides a basic positive `readlink(2)` smoke test against a per-process symbolic link.

## Important APIs/Data Structures
Uses globals `fname`, `buf`, `symlnk`, `fd`, `exp_enos[]`, and LTP `TEST(readlink(symlnk, buf, 255))`.

## Control Flow
`setup()` creates a temporary file, closes it, and creates a symlink named from the process id. The test loop calls `readlink()` and reports failure on `-1`; otherwise it reports the returned byte count under functional testing.

## Dependencies
Depends on `open`, `close`, `symlink`, `readlink`, `getpid`, temporary directories, signals, and LTP headers.

## Integration Points
Complements `readlink01.c` with a simpler SGI-style positive syscall exposure test in the winsup LTP suite.

## Risks
The test does not validate buffer contents, only that the call succeeds. Symlink creation warning does not stop setup, so a failed `symlink()` can later produce a readlink failure.

## Test/Build Signals
Expected pass output reports `readlink(<symlink>, buf, 255) returned <count>`. Build requires symlink/readlink declarations.
