# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/fstat04.c

## Purpose

`fstat04.c` is a functional `fstat(2)` test for a read/write descriptor. It verifies that metadata returned for a created file matches expected owner, group, size, and mode.

## Important APIs/Data Structures

- Source `TCID` is `"fstat01"` although the filename is `fstat04.c`; `TST_TOTAL=1`.
- Constants include `FILE_MODE=0644`, `TESTFILE`, `FILE_SIZE=1024`, `BUF_SIZE=256`, and `MASK=0777`.
- Globals `User_id`, `Group_id`, and `fildes`.
- Uses `struct stat stat_buf` and `fstat(fildes, &stat_buf)`.

## Control Flow

Setup installs signal handling, rejects root execution, creates a temporary directory, opens the test file read/write, fills it with 1024 bytes, and records UID/GID. The loop calls `fstat`; failure is reported immediately. With functional testing enabled, the test compares returned UID, GID, size, and low permission bits against expected values. Cleanup closes the descriptor, removes temporary files, and exits.

## Dependencies

The file depends on POSIX file metadata, local ownership mapping, write/open/fstat behavior, `geteuid`, `getuid`, `getgid`, and the LTP harness.

## Integration Points

It overlaps with `fstat02.c` but covers the common read/write-open path. Its metadata checks are relevant to Cygwin's stat translation layer and filesystem permission mapping.

## Risks

Root execution is not allowed. Umask or filesystem ACL translation can change observed mode bits. The `TCID` mismatch can mislabel aggregated output. It strips `S_IFREG` from `st_mode` before comparison, so it does not verify file type.

## Test/Build Signals

`TPASS` requires `fstat` success and exact expected metadata. `TBROK` signals root execution or setup I/O failure. Build requires `struct stat`, file APIs, and LTP harness macros.
