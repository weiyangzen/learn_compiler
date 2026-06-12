# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/readlink01.c

## Purpose
Verifies that `readlink()` reads the target text from a symbolic link created during setup.

## Important APIs/Data Structures
Defines `TESTFILE`, `SYMFILE`, `FILE_MODE`, `MAX_SIZE`, and `exp_val` holding `strlen(TESTFILE)`. Uses `TEST(readlink(SYMFILE, buffer, sizeof(buffer)))`.

## Control Flow
`setup()` refuses to run as root, creates a temporary file, creates `SYMFILE` pointing to `TESTFILE`, and stores the expected target length. The loop calls `readlink()`, checks for success, compares the return value with `exp_val`, and compares the returned bytes with `TESTFILE`.

## Dependencies
Depends on `open`, `close`, `symlink`, `readlink`, `geteuid`, `memcmp`, temporary-directory cleanup, and LTP harness functions.

## Integration Points
Provides positive symlink read coverage for the winsup LTP API suite and depends on non-root execution to preserve permission-related assumptions.

## Risks
`readlink()` does not append a NUL byte, so comparisons must use the returned length; this file does that with `memcmp()`. Running as root is treated as `TBROK`.

## Test/Build Signals
Expected pass output says `readlink()` functionality on `slink_file` is correct. Build requires symlink support and `sys/stat.h` mode macros.
