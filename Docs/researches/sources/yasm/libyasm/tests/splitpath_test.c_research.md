# Research: sources/yasm/libyasm/tests/splitpath_test.c

## Purpose
Unit test for path splitting helpers on Unix and Windows path syntaxes.

## Important APIs/Data Structures
Defines `Test_Entry` with a split function pointer, input path, expected head length, and expected tail. Test cases call `yasm__splitpath_unix` and `yasm__splitpath_win` from `libyasm/file.h`.

## Control Flow
`main()` iterates the static test table, `run_test()` calls the selected splitter, compares returned head length and tail string, prints progress dots or failures, and exits success only when all cases pass.

## Dependencies
Depends on standard C headers and `libyasm/file.h`; uses `strcmp`, `sprintf`, `printf`, and process exit codes.

## Integration Points
Integrates directly with libyasm file path utilities and the test harness via stdout summary and exit status.

## Risks
Risks include fixed-size failure buffers, path escaping differences, and platform-specific assumptions around drive letters, repeated separators, and trailing slashes.

## Test/Build Signals
Build signal is compiling the C test. Runtime signal is `+N-0/N 100%` and `EXIT_SUCCESS`.
