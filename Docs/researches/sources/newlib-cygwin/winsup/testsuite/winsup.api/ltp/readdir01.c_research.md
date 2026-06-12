# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/readdir01.c

## Purpose
Creates many files in a temporary directory and verifies `readdir()` can enumerate all created entries.

## Important APIs/Data Structures
Uses custom option `-N` via `option_t options[]`, globals `Basename`, `Fname`, `Nfiles`, `Nfilearg`, and `Nflag`, plus `DIR *test_dir` and `struct dirent *dptr`.

## Control Flow
The test parses standard and `-N` options, creates a temporary directory, chooses a file count, creates numbered files, opens `.`, loops through `readdir()` while excluding `.` and `..`, compares the count with the number created, then unlinks the generated files before the next iteration.

## Dependencies
Depends on `open`, `write`, `close`, `opendir`, `readdir`, `unlink`, `dirent.h`, temporary directories, and LTP option parsing.

## Integration Points
Exercises directory enumeration inside the winsup API test suite and demonstrates test-specific LTP command-line options through `help()`.

## Risks
Any extra non-dot entries in the temporary directory cause false failures. `errno` must be reset before `readdir()` so end-of-directory is not treated as an error.

## Test/Build Signals
Expected pass output is `found all <n> that were created`. Build requires `dirent` support and LTP headers.
