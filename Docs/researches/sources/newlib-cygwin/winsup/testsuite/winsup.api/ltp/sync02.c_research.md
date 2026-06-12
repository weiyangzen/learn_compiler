# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/sync02.c

## Purpose
`sync02.c` is a functional `sync(2)` test that writes known data to a temporary file, calls `sync()`, seeks back, reads the data, and compares it to the original buffer.

## Important APIs/Data Structures
The fixture uses `open()`, `write()`, `sync()`, `lseek()`, `read()`, `memcmp()`, and `close()`. Globals `write_buffer[BUFSIZ]` and `fildes` hold the expected data and open descriptor. Constants `TEMP_FILE` and `FILE_MODE` define the file under test.

## Control Flow
`setup()` creates a temporary directory, fills `write_buffer` with alphabetic text, opens `temp_file`, and writes the data. `main()` loops over `TEST_VOID(sync())`; on success, functional mode seeks to offset zero, reads back into `read_buffer`, and compares the read bytes to `write_buffer`. `cleanup()` closes the file descriptor and removes the temp directory.

## Dependencies
It depends on POSIX file I/O, `sync()`, and the LTP framework. The test assumes data written to an open descriptor is readable through the same descriptor after a seek.

## Integration Points
The embedded `TCID` is `"sync01"` even though the source file is `sync02.c`, so result attribution may collide with `sync01.c`. Within the suite it is the stronger data-path counterpart to the simple `sync01.c` smoke test.

## Risks
The read-back check proves buffered file contents are accessible, but it cannot prove physical disk persistence after `sync()`. `memcmp()` uses `strlen(write_buffer)`, so it intentionally ignores any bytes beyond the written string. The stale `TCID` is a reporting risk.

## Test/Build Signals
Passing output reports successful `sync()` functionality. Build requires POSIX file APIs, `BUFSIZ`, and LTP support for `TEST_VOID`.
