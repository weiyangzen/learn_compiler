# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/ftruncate01.c

## Purpose

`ftruncate01.c` verifies that `ftruncate(2)` can shrink a writable file and that `fstat` reports the new expected file size.

## Important APIs/Data Structures

- `TCID="ftruncate01"` and `TST_TOTAL=1`.
- Constants: `TESTFILE`, `FILE_MODE`, `BUF_SIZE=256`, `FILE_SIZE=1024`, and `TRUNC_LEN=256`.
- Global `fildes` is the read/write descriptor under test.
- Main syscalls: `ftruncate(fildes, TRUNC_LEN)` and verification `fstat(fildes, &stat_buf)`.

## Control Flow

Setup installs signal handling, creates a temporary directory, opens `TESTFILE`, fills a 256-byte buffer with `'a'`, and writes 1024 bytes. The loop calls `ftruncate` to shrink the file to 256 bytes. On success and with functional testing enabled, it uses `fstat` to read `st_size` and compares it with `TRUNC_LEN`. Cleanup closes the descriptor, removes the temp directory, and exits.

## Dependencies

The file depends on file resizing semantics, `ftruncate`, `fstat`, write/open/close APIs, and LTP harness utilities.

## Integration Points

It provides positive shrink coverage for Cygwin's file truncation implementation, including the stat layer used to observe results.

## Risks

It does not verify file contents after truncation, only length. The comments say non-root only, but the code does not reject root. Filesystems with unusual truncation behavior or delayed metadata updates could affect the `fstat` check.

## Test/Build Signals

Pass requires `ftruncate` success and `st_size == 256`. `TFAIL` reports syscall failure or wrong size. Build requires `ftruncate`, `struct stat`, and LTP macros.
