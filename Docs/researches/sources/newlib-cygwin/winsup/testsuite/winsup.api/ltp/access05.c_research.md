# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/access05.c

## Purpose

This table-driven `access(2)` negative test covers permission denials and invalid inputs. It expects `EACCES` for denied read, write, and execute checks, `EINVAL` for an invalid mode, `EFAULT` for bad pointers, `ENOENT` for an empty pathname, and `ENAMETOOLONG` for an oversized path.

## Important APIs/Data Structures

`struct test_case_t` stores pathname, access mode, description, expected errno, and a setup callback. The setup helpers create files with modes `0333`, `0555`, `0666`, and default `FILE_MODE`; `longpath_setup` fills `Longpathname`; `get_high_address` supplies an invalid high pointer.

## Control Flow

`setup` rejects root, enters a temporary directory, and invokes each case setup callback. The main loop iterates over `Test_cases`, substitutes `get_high_address()` for the sentinel buffer, calls `access`, and compares `TEST_ERRNO` with the table entry.

## Dependencies

It depends on LTP harness macros, POSIX permission enforcement, `PATH_MAX`, and Cygwin's errno mapping for invalid user pointers. The run must be non-root.

## Integration Points

The test stresses the winsup pathname and permission layers from one syscall entry point, while `TEST_EXP_ENOS` records the expected errno set for harness reporting.

## Risks

Root bypasses access checks, so the test aborts for effective UID 0. The high-address test is architecture/runtime dependent. Filesystems with ACL or execute-bit behavior that differs from traditional mode bits can affect `EACCES` cases.

## Test/Build Signals

Passing output consists of eight expected failures with matching errno values. Build requires `PATH_MAX`, `get_high_address`, and the harness headers; runtime setup failures should be separated from access errno regressions.
