# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/lstat02.c

## Purpose
This file is a basic `lstat(2)` test for symbolic links. It creates a regular file, creates a symlink to it, and verifies that `lstat` on the symlink path succeeds.

## Important APIs/Data Structures
The test uses `open`, `close`, `symlink`, `readlink`, `strcmp`, `lstat`, and LTP macros. Important globals include `fname`, `symlnk`, `buf`, `fd`, and `struct stat statter`.

## Control Flow
Setup creates a temporary directory, creates a regular file named with the process ID, and creates a symlink named `lnfile_<pid>`. It verifies the symlink target with `readlink`. Each test iteration calls `TEST(lstat(symlnk, &statter))` and reports failure on `-1`; functional mode reports pass on success without inspecting `statter`.

## Dependencies
Dependencies include symlink support, `readlink`, `lstat`, and the LTP temporary directory helper. The setup uses `tst_sig(FORK, ...)`, unlike many no-fork tests.

## Integration Points
This validates Cygwin symlink metadata lookup through `lstat`, which should inspect the link itself rather than following it.

## Risks
The functional check does not assert `S_ISLNK(statter.st_mode)`, so it only verifies successful lookup. `readlink` does not null-terminate by contract, but the code compares `buf` with `strcmp`.

## Test/Build Signals
Expected pass reports `lstat(<symlink>, &statter) returned 0`. Build requires symlink-capable filesystem support and LTP harness headers.
