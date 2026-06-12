# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/fstat01.c

## Purpose

`fstat01.c` is a phase-one smoke test for `fstat(2)`. It verifies that `fstat` succeeds on a newly created read/write temporary file descriptor.

## Important APIs/Data Structures

- `TCID="fstat01"` and `TST_TOTAL=1`.
- Globals `fname`, `fd`, and `struct stat statter`.
- `exp_enos[]={0, 0}` declares no expected errno failures.
- Main syscall under test: `fstat(fd, &statter)`.
- Harness APIs include `TEST`, `TEST_EXP_ENOS`, `TEST_LOOPING`, `TEST_ERROR_LOG`, and `tst_resm`.

## Control Flow

`main()` parses options, calls `setup()`, registers expected errnos, and loops. Each iteration resets `Tst_count`, invokes `fstat`, reports `TFAIL` with errno on `-1`, and otherwise reports a pass when functional testing is enabled. `setup()` installs signal handling, enters a temporary directory, honors pause, constructs `tfile_<pid>`, and opens it `O_RDWR|O_CREAT`. `cleanup()` prints harness cleanup information, closes the descriptor, removes temporary files, and exits.

## Dependencies

The test depends on `<sys/stat.h>`, `<sys/fcntl.h>`, file creation/opening, errno/string support, signal handling, and the LTP harness.

## Integration Points

It provides a simple winsup API regression point for descriptor-to-stat plumbing. It does not compare returned fields, leaving deeper metadata validation to `fstat02.c` and `fstat04.c`.

## Risks

The test passes on any nonnegative `fstat` result and does not inspect `st_mode`, size, owner, or timestamps. Setup and cleanup assume normal temporary-directory isolation. A close warning after a pass could still indicate descriptor lifecycle issues.

## Test/Build Signals

Build requires `struct stat` and `fstat`. Runtime `TPASS` indicates the syscall succeeded; `TFAIL` includes errno and strerror. Cleanup emits `TWARN` on close failure.
