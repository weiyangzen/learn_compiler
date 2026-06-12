# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/unlink06.c

## Purpose
`unlink06.c` verifies that `unlink(2)` removes a FIFO. It creates a named pipe with `mkfifo()`, unlinks it, and functionally checks that the pathname no longer exists.

## Important APIs/Data Structures
The fixture uses `mkfifo()`, `unlink()`, `access(F_OK)`, and LTP macros. Global `Fname[255]` holds a PID-derived FIFO name. Helper `create_file()` creates the FIFO before each loop iteration.

## Control Flow
`setup()` installs signal handling, creates a temp directory, pauses if requested, and formats the FIFO name. Each loop iteration calls `create_file()`, then `TEST(unlink(Fname))`. On success, functional mode calls `access(Fname, F_OK)` and fails if the FIFO still exists. `cleanup()` removes the temp directory.

## Dependencies
The test depends on POSIX FIFO support, `mkfifo()`, path removal semantics, and LTP temporary-directory cleanup.

## Integration Points
`TCID = "unlink06"` and `TST_TOTAL = 1` identify it as the FIFO-specific counterpart to `unlink05.c`.

## Risks
Filesystems without FIFO support will break in setup rather than report an unlink-specific failure. The non-functional path increments `Tst_count` manually instead of reporting a pass. The FIFO is recreated on every iteration, so failure cleanup depends on `tst_rmdir()`.

## Test/Build Signals
Passing output reports successful unlink and confirms `access()` no longer finds the FIFO. Build requires `mkfifo()`, `access()`, and LTP headers.
