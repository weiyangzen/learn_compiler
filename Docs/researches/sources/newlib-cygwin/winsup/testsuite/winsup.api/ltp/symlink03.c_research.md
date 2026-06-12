# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/symlink03.c

## Purpose
`symlink03.c` verifies negative `symlink(2)` behavior. It expects failures for permission denial, existing symlink path, invalid link pathname addresses, too-long link names, empty link names, and, outside Cygwin, non-directory path components.

## Important APIs/Data Structures
`Test_cases[]` stores target file, link path, description, expected errno, and setup function. Helpers include `setup1()` for `EACCES`, `setup2()` for `EEXIST`, `setup3()` for `ENOTDIR`, `longpath_setup()` for `ENAMETOOLONG`, and `no_setup()`. It also uses external `get_high_address()` for invalid pointer testing.

## Control Flow
`main()` parses options, calls `setup()`, then loops over the table. The high-address sentinel is converted to an invalid pointer immediately before `symlink()` is called. Each case expects `TEST_RETURN == -1` and compares `TEST_ERRNO` to the table value. `setup()` creates the temporary directory and runs every setup callback before test execution. `cleanup()` restores `DIR_TEMP` permissions and removes the temp tree.

## Dependencies
The file depends on POSIX symlink and permission semantics, `PATH_MAX`, `chmod()`, `mkdir()`, and LTP helpers. The `ENOTDIR` case is excluded under `__CYGWIN__`.

## Integration Points
It uses `TCID = "symlink03"` but sets `TST_TOTAL = 1` despite iterating through several table cases, so LTP result counts may not reflect individual checks. It complements positive symlink tests in the same directory.

## Risks
`cleanup()` unconditionally tries to `chmod(DIR_TEMP, MODE_RWX)` even though directory creation can be affected by earlier failures; if setup fails partway, cleanup may itself break. Invalid pointer behavior can differ by runtime. Running as root may defeat the intended `EACCES` case despite the comment recommending a non-super-user.

## Test/Build Signals
Passing output reports expected errno for each negative `symlink()` condition. Build requires `sys/stat.h`, `fcntl`, and LTP support for invalid-address helpers.
