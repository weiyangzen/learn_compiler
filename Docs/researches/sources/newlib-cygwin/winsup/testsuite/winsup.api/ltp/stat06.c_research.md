# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/stat06.c

## Purpose
`stat06.c` is another negative-path `stat(2)` suite, covering missing files, empty paths, missing intermediate components, too-long paths, invalid pathname addresses, and invalid `struct stat *` addresses. Non-Cygwin builds also include a regular-file-as-directory `ENOTDIR` case.

## Important APIs/Data Structures
`Test_cases[]` maps pathname, stat buffer pointer, description, expected errno, and setup function. Helpers include `high_address_setup()`, `longpath_setup()`, `filepath_setup()`, `no_setup()`, and `sig11_handler()`. It uses `stat()`, `creat()`, `close()`, `sigaction()`, `setjmp()`, and `longjmp()` to recover from invalid output-buffer faults.

## Control Flow
`main()` parses options, runs `setup()`, and loops over table entries. Most cases call `TEST(stat(fname, stbuf))` directly. The invalid output-buffer case installs a temporary `SIGSEGV` handler and translates a segmentation fault into `TEST_RETURN = -1` and `TEST_ERRNO = EFAULT`. Success is a failed `stat()` with the expected errno. `setup()` builds temp files and synthetic path strings before the test loop.

## Dependencies
The test depends on LTP support, POSIX path handling, `PATH_MAX`, signal actions, and an external `get_high_address()` helper. Cygwin conditional compilation alters the active case set.

## Integration Points
It uses `TCID = "stat06"` and adjusts behavior through LTP's standard option parser. It complements `stat03.c` with a broader table and explicit invalid output-buffer handling.

## Risks
Recovering from `SIGSEGV` with `setjmp`/`longjmp` is inherently platform-sensitive. `TST_TOTAL = 8` may not match active Cygwin cases because `ENOTDIR` is omitted. Some table setup mutates `Test_cases[ind].pathname`, making repeated setup assumptions important.

## Test/Build Signals
Passing output reports each bad path or pointer as a `stat()` failure with the expected errno. Build requires signal and setjmp support in addition to the LTP framework.
