# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/symlink05.c

## Purpose
`symlink05.c` verifies that `symlink(2)` can create a link whose target path does not currently exist. It checks the link object with `lstat()` rather than requiring the target to be resolvable.

## Important APIs/Data Structures
The file uses `symlink()`, `lstat()`, `S_ISLNK()`, `unlink()`, and LTP option/reporting macros. Constants `TESTFILE` and `SYMFILE` supply a nonexistent target path and a link name.

## Control Flow
`main()` parses options, calls `setup()`, and loops over `symlink(TESTFILE, SYMFILE)`. On success, functional mode calls `lstat(SYMFILE, &stat_buf)` and checks `S_ISLNK(stat_buf.st_mode)`. The symlink is removed after each iteration. `setup()` only creates and enters a temporary directory; it intentionally does not create `TESTFILE`.

## Dependencies
The behavior depends on POSIX semantics allowing dangling symlinks. The LTP harness supplies temporary-directory isolation and standard loop/functional-test controls.

## Integration Points
The file is named `symlink05.c` but embeds copied metadata with test name `symlink02` and `TCID = "symlink02"`. It is conceptually the dangling-target counterpart to `symlink04.c`.

## Risks
The stale `TCID` can misattribute results. Some non-POSIX or restricted filesystems may disallow symlinks or represent them through compatibility files, causing `lstat()`/`S_ISLNK()` behavior to diverge from POSIX expectations.

## Test/Build Signals
Passing output reports successful symlink functionality for a nonexistent target. Build requires symlink and `lstat()` declarations and the LTP harness.
