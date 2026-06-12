# Research: sources/newlib-cygwin/libgloss/m68k/sim-inbyte.c

## Purpose
Implements a one-byte console input helper for M68K simulator code.

## Important APIs/Data Structures
`inbyte()` reads descriptor 0 into a local char and returns the byte or `-1`.

## Control Flow
Calls `read(0, &c, 1)`, treats zero or negative returns as EOF/error, otherwise widens the char to int.

## Dependencies
Depends on the simulator `read` syscall wrapper and `<unistd.h>`.

## Integration Points
Used by low-level console routines and tests that operate through libgloss `inbyte` rather than stdio.

## Risks
Signedness of `char` can affect bytes above 0x7f; error and EOF are collapsed to `-1`.

## Test/Build Signals
Build signal is a C object in the simulator BSP; runtime signal is single-character input from stdin.
