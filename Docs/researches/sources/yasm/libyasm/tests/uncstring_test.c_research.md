# Research: sources/yasm/libyasm/tests/uncstring_test.c

## Purpose
Unit test for C-style string unescaping, including standard escapes, hexadecimal escapes, octal escapes, embedded NUL output, and warnings.

## Important APIs/Data Structures
Defines `Test_Entry` with input bytes/length, expected output bytes/length, and optional expected warning. Calls `yasm_unescape_cstring`, `yasm_warn_fetch`, `yasm_errwarn_initialize`, and `yasm_errwarn_cleanup`.

## Control Flow
`main()` initializes warning state, iterates tests, copies exact input lengths into a local buffer, unescapes in place, checks length/content/warning text, prints progress, frees warning strings, and exits by failure count.

## Dependencies
Depends on `util.h`, `libyasm/errwarn.h`, `libyasm/file.h`, standard C library functions, and libyasm allocation for warning strings.

## Integration Points
Integrates string parsing helpers with the warning subsystem, proving warning fetch/cleanup works during repeated tests.

## Risks
Risks include signed char display in diagnostics, fixed-size buffers, embedded NUL comparisons, and exact warning string coupling.

## Test/Build Signals
Build signal is compiling the C test. Runtime signal is all dots, zero failures, and `EXIT_SUCCESS`.
