# Research: sources/newlib-cygwin/winsup/utils/mingw/testsuite.cc

## Purpose
`testsuite.cc` is the executable driver for testing the MinGW `path.cc` POSIX-to-Win32 path translation layer. It substitutes deterministic mount and current-directory state so path conversion can be checked without reading the host system.

## Important APIs/Data Structures
- `curtest` indexes the current `testsuite_tests` entry from `testsuite.h`.
- `testsuite_getcwd` replaces `GetCurrentDirectory` under `TESTSUITE`.
- `testsuite_read_mounts` replaces the normal mount-table reader and copies `test_mount_table` into `mount_table`.
- `cygwin_dll_path` is defined to satisfy the shared path implementation.

## Control Flow
`main` iterates over all test entries until a NULL POSIX path sentinel. For each test, it calls `cygpath`, compares the result to the expected Win32 path, prints a PASS/FAIL line with cwd/input/expected/actual, and accumulates totals. It exits nonzero if any test failed.

## Dependencies
The file depends on `path.h`, `testsuite.h`, and the shared `path.cc` implementation compiled with `-DTESTSUITE`. It uses Win32 type definitions for the replacement `GetCurrentDirectory` signature.

## Integration Points
The test hooks declared in `path.h` are active when the shared path implementation is compiled with `TESTSUITE` rewiring.

## Risks
The test matrix is deterministic but narrow: it covers common absolute, relative, `/usr/bin`/`/usr/lib`, alternate mount, and UNC translations. It does not exercise symlink parsing, fstab parsing, malformed mount tables, or all cygdrive cases.

## Test/Build Signals
Source-visible build signals are the `path.h` and `testsuite.h` includes plus the definitions of `testsuite_getcwd`, `testsuite_read_mounts`, and `cygwin_dll_path` required by the shared path implementation. The program's own summary and exit code are the test oracle.
