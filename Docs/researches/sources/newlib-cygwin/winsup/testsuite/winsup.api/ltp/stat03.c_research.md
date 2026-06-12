# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/stat03.c

## Purpose
`stat03.c` is a negative `stat(2)` errno test. It checks inaccessible addresses, too-long paths, empty paths, missing files, and, outside Cygwin, permission-denied path traversal and non-directory path components.

## Important APIs/Data Structures
The key table is `Test_cases[]`, a list of pathnames, descriptions, expected errno values, and setup functions. Setup helpers include `setup1()` for `EACCES`, `setup2()` for `ENOTDIR`, `longpath_setup()` for `ENAMETOOLONG`, and `no_setup()`. It uses `stat()`, `mkdir()`, `open()`, `close()`, `chmod()`, and external `get_high_address()`.

## Control Flow
`main()` parses options, calls global `setup()`, then loops over `Test_cases`. For the `High_address_node` sentinel it resolves a deliberately invalid pointer with `get_high_address()`. Each case expects `stat()` to return `-1` and set the table's errno. `setup()` creates a temporary directory and invokes each case-specific setup function. `cleanup()` restores restricted directory permissions on non-Cygwin builds and removes the temp tree.

## Dependencies
The test depends on LTP, POSIX path resolution semantics, `PATH_MAX`, and an LTP-provided invalid-address helper. `#ifndef __CYGWIN__` removes `EACCES` and `ENOTDIR` cases for Cygwin.

## Integration Points
The file is registered as `TCID = "stat03"` with `TST_TOTAL = 6`, though the active table has fewer cases on Cygwin because of conditional compilation. It extends the positive `stat01`/`stat02` coverage with expected failures.

## Risks
`TST_TOTAL` is static and can overstate active cases on Cygwin. Invalid pointer tests may produce signals instead of clean `EFAULT` depending on runtime/kernel behavior. Cleanup assumes `DIR_TEMP` exists on non-Cygwin builds.

## Test/Build Signals
Passing output reports `stat()` failures with expected errno values. Build requires `get_high_address()` from the LTP support library and POSIX headers for file and directory setup.
