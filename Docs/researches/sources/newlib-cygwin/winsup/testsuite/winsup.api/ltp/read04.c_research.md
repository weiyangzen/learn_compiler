# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/read04.c

## Purpose
Checks that reading more bytes than were written returns the actual byte count and preserves the written data.

## Important APIs/Data Structures
Uses `TST_SIZE=26`, `palfa="ABCDEFGHIJKLMNOPQRSTUVWXYZ"`, `fname`, `fild`, local `prbuf`, and LTP `TEST(read(rfild, prbuf, BUFSIZ))`.

## Control Flow
`setup()` creates a temporary file and writes the 26-byte alphabet payload. Each loop reopens it read-only, reads up to `BUFSIZ`, expects a return of 26, compares `prbuf` against `palfa`, closes the descriptor, and reports pass.

## Dependencies
Depends on `creat`, `write`, `open`, `read`, `memcmp`, `close`, `unlink`, temporary directories, and LTP.

## Integration Points
Although the source filename is `read04.c`, its `TCID` string is `read01`; it still participates as a separate winsup LTP source file focused on read count semantics.

## Risks
The duplicate `TCID` can confuse result attribution. The test assumes no extra data is present in the file and that a single read reaches EOF after the written payload.

## Test/Build Signals
Expected pass output is `functionality of read() is correct`. Build requires file creation and standard I/O syscall declarations.
