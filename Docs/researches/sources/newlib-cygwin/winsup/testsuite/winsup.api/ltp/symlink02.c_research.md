# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/symlink02.c

## Purpose
`symlink02.c` is a basic `symlink(2)` smoke test from the SGI-style LTP suite. It creates a regular file and then creates a symbolic link pointing to that file.

## Important APIs/Data Structures
The test uses `open()`, `close()`, `symlink()`, `unlink()`, and LTP macros. Persistent state is held in `fname[255]`, `symlnk[255]`, and `fd`. `exp_enos` declares no expected failure errno.

## Control Flow
`main()` parses options, calls `setup()`, registers expected errors, and loops. Each iteration calls `TEST(symlink(fname, symlnk))`, reports failure, reports pass on success when functional testing is enabled, and unlinks the symlink so the next loop can recreate it. `setup()` creates a temporary directory, creates the target file, closes it, and derives the symlink name from the PID.

## Dependencies
It depends on symlink-capable filesystem behavior, POSIX file creation, and the LTP harness. Unlike `symlink04.c`, it does not validate the created path with `lstat()`.

## Integration Points
`TCID = "symlink02"` and `TST_TOTAL = 1` identify it as a one-case test under `winsup.api/ltp`. It is a lightweight companion to the more detailed `symlink01.c` matrix and the IBM `symlink04.c`/`symlink05.c` functional checks.

## Risks
The functional path does not inspect the created symlink, so a filesystem or compatibility layer bug that returns success but creates the wrong object would not be caught here. Reusing the same symlink name across loop iterations depends on successful `unlink()`.

## Test/Build Signals
Passing output reports `symlink(<target>, <link>) returned 0`. Build requires a declaration for `symlink()` and the LTP framework.
