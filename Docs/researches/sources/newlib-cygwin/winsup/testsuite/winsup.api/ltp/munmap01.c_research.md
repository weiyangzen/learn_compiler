# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/munmap01.c

## Purpose
Validates that `munmap()` can unmap a full mapped file-backed region and that touching the unmapped address raises `SIGSEGV`.

## Important APIs/Data Structures
The test uses LTP harness state `TCID`, `TST_TOTAL`, `Tst_count`, `TEST()`, `TEST_LOOPING()`, `STD_FUNCTIONAL_TEST`, `tst_resm()`, and `tst_brkm()`. Local globals `addr`, `fildes`, and `map_len` track the mapping.

## Control Flow
`main()` parses standard options, calls `setup()` each iteration, runs `TEST(munmap(addr, map_len))`, then writes to `*addr` during functional testing. `setup()` installs the default signal handler plus a `SIGSEGV` handler, creates a temporary file, extends it with `lseek()` and `write()`, maps three pages with `mmap()`, and records the returned address. `sig_handler()` reports pass on `SIGSEGV`; `cleanup()` closes/removes test resources.

## Dependencies
Depends on POSIX file, memory mapping, signal, and temporary-directory behavior through `open`, `lseek`, `write`, `mmap`, `munmap`, `signal`, `close`, `test.h`, and `usctest.h`.

## Integration Points
Integrates with the Cygwin winsup LTP API tests and relies on the harness to drive looping, option parsing, result reporting, pauses, and cleanup.

## Risks
The success signal depends on an actual fault after unmapping; platforms with unusual mapping or signal behavior can turn the functional check into a crash or false failure. Re-running `setup()` per loop also makes cleanup ordering important.

## Test/Build Signals
Expected pass output is `munmap()` returning zero followed by the `SIGSEGV` handler reporting that the unmapped region is inaccessible. Build requires `sys/mman.h` and the LTP support headers.
