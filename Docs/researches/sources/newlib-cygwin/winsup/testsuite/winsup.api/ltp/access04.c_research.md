# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/access04.c

## Purpose

This file verifies that `access(TESTFILE, F_OK)` succeeds for an existing file when pathname search permission is available, even after the file itself is chmodded to mode `0`. The embedded `TCID` and comments call it `access01`, so the source filename and test identifier are not aligned.

## Important APIs/Data Structures

Key APIs are `mkdir`, `chmod`, `open`, `close`, `access`, `stat`, `geteuid`, `tst_tmpdir`, and `tst_rmdir`. Constants define `TESTDIR`, `TESTFILE`, directory mode bits, and initial file mode bits. `struct stat` is used for functional cross-checking.

## Control Flow

`setup` rejects root, creates a temp directory, creates `testdir/testfile`, ensures directory search permissions, closes the file, and removes all file permissions. The loop calls `access(TESTFILE, F_OK)` and uses `stat` to confirm the file exists.

## Dependencies

The test depends on the LTP harness, POSIX file-permission semantics, and a non-root effective UID. It includes file, stat, errno, string, and signal headers.

## Integration Points

Within winsup, this checks Cygwin's `access(F_OK)` path separately from read/write/execute permission checks. The temp-directory lifecycle is owned by the harness.

## Risks

Running as root is intentionally broken out because root can bypass permission assumptions. Filesystems with unusual permission handling could make setup or the access/stat relationship misleading. The `TCID` mismatch can confuse result aggregation.

## Test/Build Signals

A passing run creates the file, receives `0` from `access(..., F_OK)`, and successfully stats the same path. Setup failures around permissions, `mkdir`, or `open` should be treated as environment signals rather than syscall failures.
