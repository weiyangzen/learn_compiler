# Research: sources/valgrind/gdbserver_tests/main_pic.c

## Purpose
PIE/PIC fixture for gdbserver tests involving relocated executable addresses and function calls.

## Important APIs/Data Structures
Defines `another_func(char *msg)` and `main`. Uses `uintptr_t` and `PRIxPTR` to print function addresses portably.

## Control Flow
`main` prints the address of `main`, prints the address of `another_func`, calls `another_func("called from main")`, and returns zero.

## Dependencies
Depends on `<inttypes.h>`, stdio, and PIE flags supplied by the makefile.

## Integration Points
Built conditionally as `main_pic` for `mcmain_pic` tests when platform/GDB support is adequate.

## Risks
Address values are inherently variable under PIE/ASLR and must be filtered or matched flexibly. GDB versions before the gated threshold may mishandle this test.

## Test/Build Signals
Expected stdout includes two address lines and `another func called msg called from main`.
