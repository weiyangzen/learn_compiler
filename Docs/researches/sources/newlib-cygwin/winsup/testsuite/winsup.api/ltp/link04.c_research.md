# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/link04.c

## Purpose
This is a negative test matrix for `link(2)`. It verifies expected errno values for invalid source paths, invalid destination paths, and attempts to link onto an existing file.

## Important APIs/Data Structures
The central structure is `struct test_case_t`, which stores source path, source description, destination path, destination description, expected errno, and setup callbacks. Helper setup routines create regular files, long pathnames, and directories. The test uses `link`, `creat`, `mkdir`, `get_high_address`, and LTP macros.

## Control Flow
Setup creates a temporary directory and runs each test case's setup callbacks once. The main loop walks `Test_cases`, resolves `High_address` placeholders to `get_high_address()`, then calls `TEST(link(fname1, fname2))`. Functional mode passes only when the call fails and `TEST_ERRNO` matches the expected case value. Any successful link in the negative matrix is a failure.

## Dependencies
The file depends on invalid pointer handling, pathname validation, hard-link semantics, `PATH_MAX`, and the LTP helper `get_high_address`. It has a `#ifndef __CYGWIN__` guard around one ENOTDIR case for a regular file in the source path.

## Integration Points
This test ties Cygwin's path conversion and filesystem error mapping to POSIX `link` expectations. It is especially relevant for errno compatibility.

## Risks
The declared `TST_TOTAL=14` can differ from the compiled number of cases because one case is excluded under `__CYGWIN__`. Invalid address tests can be sensitive to platform memory probing behavior.

## Test/Build Signals
Expected results are per-case passes for `ENOENT`, `ENOTDIR` where compiled, `ENAMETOOLONG`, `EFAULT`, and `EEXIST`. Build requires `get_high_address` from the local test support.
