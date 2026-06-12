# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/stat02.c

## Purpose
`stat02.c` validates that `stat(2)` succeeds even when the target file's mode is changed to write-only permissions. The intended contract is that metadata lookup does not require read permission on the file itself.

## Important APIs/Data Structures
The fixture uses `open()`, repeated `write()`, `close()`, `chmod()`, `stat()`, `getuid()`, and `getgid()`. Constants define `FILE_MODE`, `NEW_MODE` (`0222`), `FILE_SIZE`, `BUF_SIZE`, and `MASK`. The only data structure under test is `struct stat`, especially `st_uid`, `st_gid`, `st_size`, and `st_mode`.

## Control Flow
After option parsing and setup, `main()` loops through `TEST(stat(TESTFILE, &stat_buf))`. On success, functional mode clears the regular-file type bit and compares owner, group, size, and permissions against the setup state. `setup()` creates a temporary directory, writes a 1 KiB file, closes it, changes permissions to `NEW_MODE`, and stores the current UID/GID. `cleanup()` removes the temporary directory.

## Dependencies
This file depends on POSIX file permission semantics and the LTP harness. It includes disabled root/nobody switching code, so the actual test runs under the invoking user and does not enforce non-root behavior.

## Integration Points
`TCID = "stat02"` and `TST_TOTAL = 1` make this a single-case LTP test. It is closely paired with `stat01.c`, using the same structure but changing the final permission mask to exercise metadata lookup independent of read access.

## Risks
Because write-only permissions are applied to a file owned by the current user, unusual ACL or Cygwin permission mapping behavior could affect observed mode bits. The disabled user-switch path limits coverage of permission-denied scenarios. `stat_buf.st_mode &= ~S_IFREG` assumes the file type bit layout expected by POSIX.

## Test/Build Signals
Success is a `TPASS` message that `stat(2)` on `testfile` is functional despite `0222` mode. Build signals are standard POSIX headers plus `test.h`/`usctest.h`.
