# Research: sources/newlib-cygwin/winsup/testsuite/libltp/lib/tst_tmpdir.c

## Purpose
This file creates and removes per-test temporary directories for LTP tests. `tst_tmpdir` creates or selects the work directory and changes into it; `tst_rmdir` removes it at cleanup time.

## Important APIs and Data Structures
- `tst_tmpdir()` creates a directory and calls `chdir`.
- `tst_rmdir()` recursively removes `TESTDIR` unless `TDIRECTORY` was supplied.
- `tmpdir_cleanup()` reports a warning and exits after setup failure.
- Shared globals: external `TCID`, `TST_TOTAL`, and `TESTDIR`.
- Constants include `PREFIX_SIZE`, `STRING_SIZE`, `DIR_MODE`, `TEMPDIR`, and `TDIRECTORY`.

## Control Flow
`tst_tmpdir` checks `TDIRECTORY`. If absent, it builds a three-character prefix from `TCID`, calls `tempnam(TEMPDIR, prefix)`, creates the directory with mode `0777`, and sets its group to the caller's gid. If `TDIRECTORY` is set, it uses that directory and records that cleanup should be skipped. It then changes to `TESTDIR`, reporting `TBROK` on failure and attempting cleanup only for created directories.

`tst_rmdir` exits early when `TDIRECTORY` is set or `TESTDIR` is null. It refuses to remove `/` or paths containing `*`, derives the parent directory, changes there, and calls `rmobj(TESTDIR, &errmsg)`.

## Dependencies
- `test.h` for harness macros and environment constants.
- `rmobj.h` for recursive deletion.
- POSIX APIs: `tempnam`, `mkdir`, `chown`, `getgid`, `chdir`, `getcwd`, `rmdir`, string functions.

## Integration Points
Tests use this with `tst_sig` cleanup and `tst_exit`. `access01.c` is an example: setup calls `tst_tmpdir`, cleanup calls `tst_rmdir`.

## Risks
- `tempnam` is legacy and can have race/security issues.
- Cleanup depends on global `TESTDIR`; callers modifying it can make removal dangerous, though `/` and `*` are guarded.
- Some path construction uses fixed `PATH_MAX` buffers and `strcpy`.
- If `TDIRECTORY` is set, no cleanup is attempted, so tests can leave files behind intentionally.

## Test/Build Signals
- A `UNIT_TEST` interactive main can call `tst_tmpdir`, `tst_rmdir`, and `tst_exit`.
- Runtime signals are `TBROK`/`TWARN` messages from the harness and successful removal of created directories.
