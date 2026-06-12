# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/fstat02.c

## Purpose

`fstat02.c` verifies functional metadata returned by `fstat(2)` for a file descriptor that is not opened for reading. It confirms owner, group, size, and permission bits on a write-only test file.

## Important APIs/Data Structures

- `TCID="fstat02"` and `TST_TOTAL=1`.
- Constants `FILE_MODE=0644`, `TESTFILE="testfile"`, `FILE_SIZE=1024`, `BUF_SIZE=256`, and `MASK=0777`.
- Globals `User_id`, `Group_id`, and `fildes`.
- Main data structure: `struct stat stat_buf`.
- Main syscall: `fstat(fildes, &stat_buf)`.

## Control Flow

Setup rejects root/effective UID zero, installs signal handling, creates a temp directory, opens `TESTFILE` write-only with `FILE_MODE`, writes 1024 bytes of known data, and records process UID/GID. The test loop calls `fstat`. On success and with functional testing enabled, it compares `st_uid`, `st_gid`, `st_size`, and `st_mode & MASK` with expected values. Cleanup closes the descriptor, removes the temporary directory, and exits.

## Dependencies

The file depends on file metadata semantics, write-only descriptor support for `fstat`, `getuid`, `getgid`, `geteuid`, file I/O, and LTP harness APIs.

## Integration Points

It exercises Cygwin's stat metadata path independently from read permission, complementing the simpler smoke test in `fstat01.c`.

## Risks

It must run as a non-root user and can break under permission/ownership translation differences. `umask` may affect created file mode unless the harness normalizes it. Filesystems with unusual ownership mapping can fail the UID/GID comparison even if `fstat` works.

## Test/Build Signals

`TPASS` requires syscall success plus exact UID, GID, size, and mode matches. Root execution is `TBROK`. Build requires `struct stat`, write, open, and LTP harness definitions.
