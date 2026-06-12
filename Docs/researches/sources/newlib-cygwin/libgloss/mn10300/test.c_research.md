# Research: sources/newlib-cygwin/libgloss/mn10300/test.c

## Purpose
This mn10300 test program exercises the low-level `write` path by alternating two static messages with a busy-loop delay.

## Important APIs/Data Structures
Important symbols: `send_msg1`, `send_msg2`, `delay`, `main`. Syscall references: none visible in this file. Data structures/macros: none visible in this file.

## Control Flow
`main` loops ten times, calls `send_msg1`, spins in `delay`, calls `send_msg2`, spins again, and returns zero.

## Dependencies
It includes `stdio.h` and `string.h`, and it calls `write` with `strlen`-computed message lengths.

## Integration Points
It is a small smoke test for the board-support library rather than a runtime hook.

## Risks
The delay loop is timing- and optimization-sensitive, and the program only verifies visible output, not syscall error handling.

## Test/Build Signals
This is a direct smoke-test source: successful execution should print the two hard-coded messages repeatedly through the target `write` implementation.
