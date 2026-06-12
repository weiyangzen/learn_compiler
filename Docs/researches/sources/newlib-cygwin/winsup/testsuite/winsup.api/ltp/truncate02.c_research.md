# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/truncate02.c

## Purpose
`truncate02.c` tests both shrinking and extending with `truncate(2)`. It shrinks a 1024-byte file to 256 bytes, verifies only 256 bytes can be read, extends it to 512 bytes, and checks the newly extended region is zero-filled.

## Important APIs/Data Structures
The test uses `open()`, `write()`, `truncate()`, `stat()`, `lseek()`, `read()`, and `close()`. Globals `fd` and `tst_buff[BUF_SIZE]` preserve the open test file and scratch buffer. Constants `TRUNC_LEN1` and `TRUNC_LEN2` define the shrink and extension sizes.

## Control Flow
`setup()` creates the temp file and writes 1 KiB of `a` bytes, leaving it open. `main()` truncates to `TRUNC_LEN1`, stats the size, seeks to the start, reads until EOF to count readable bytes, truncates again to `TRUNC_LEN2`, stats the new size, seeks to offset `TRUNC_LEN1`, and reads the extension looking for nonzero bytes. Functional pass requires both sizes, the first read length, and zero-fill check to match expectations. `cleanup()` closes the descriptor and removes the temp directory.

## Dependencies
It depends on POSIX truncate extension semantics, where bytes between old EOF and new EOF read as zero. It also depends on open-file descriptor behavior after path-based `truncate()`.

## Integration Points
`TCID = "truncate02"` and `TST_TOTAL = 1` place it in the LTP API suite as the deeper truncate test.

## Risks
`read_len` and `err_flag` are initialized before the loop and not reset per loop iteration, so repeated `-i` runs can accumulate stale counts. The file is not restored to its original 1024-byte contents between loop iterations, making repeated loops less isolated. `off_t` values are printed with `%d` in failure messages.

## Test/Build Signals
Passing output reports successful `truncate(2)` functionality on `testfile`. Build requires `truncate()`, `lseek()`, `read()`, and LTP headers.
