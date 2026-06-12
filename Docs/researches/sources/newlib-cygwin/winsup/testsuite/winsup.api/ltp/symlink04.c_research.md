# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/symlink04.c

## Purpose
`symlink04.c` functionally checks successful creation of a symlink to an existing regular file. It creates `testfile`, calls `symlink(TESTFILE, SYMFILE)`, then uses `lstat()` and `S_ISLNK()` to confirm the link exists as a symbolic link.

## Important APIs/Data Structures
The main APIs are `open()`, `close()`, `symlink()`, `lstat()`, `unlink()`, and LTP reporting macros. Constants `TESTFILE`, `SYMFILE`, and `FILE_MODE` define the fixture. `struct stat stat_buf` is used to inspect the symlink itself rather than the target.

## Control Flow
After option parsing and `setup()`, `main()` loops. Each iteration creates the symlink, validates it with `lstat()` when functional testing is on, unlinks the symlink, and increments `Tst_count`. `setup()` installs signal handlers, pauses if requested, creates a temporary directory, creates the target file, and closes it. `cleanup()` removes the temp directory.

## Dependencies
The file depends on POSIX symlink semantics and the LTP harness. It uses `lstat()` specifically so the link object is examined without following it.

## Integration Points
The source path is `symlink04.c`, but the embedded comment labels it "symlink01" and `TCID` is also set to `"symlink01"`. In the build harness, that can make results appear under the wrong test id unless the runner overrides or renames executable context.

## Risks
The stale `TCID` and copied comments are the biggest integration risk because they can confuse result attribution. The loop always unlinks `SYMFILE`; if `symlink()` failed before creating it, that cleanup path is skipped, but if validation fails after creation, `tst_brkm()` exits through cleanup without explicitly unlinking first.

## Test/Build Signals
Passing output says symlink functionality is successful. Build requires `S_ISLNK`, `lstat`, and symlink support in the target filesystem.
