# Research: sources/newlib-cygwin/libgloss/mips/test.c

## Purpose
Provides a minimal smoke-test program for MIPS libgloss console output.

## Important APIs/Data Structures
Declares external `outbyte(unsigned char)` and `print(const char *)`. Defines `main`.

## Control Flow
`main` writes one raw character `'z'` through `outbyte`, then writes a string through `print`, and returns `0`.

## Dependencies
Depends on monitor or board support supplying `outbyte` and `print`. It has no includes.

## Integration Points
Useful as a small link/runtime test for the selected libgloss backend, especially serial or monitor output paths.

## Risks
The program cannot validate input or errno behavior. If `print` is unavailable in the selected runtime, linking fails.

## Test/Build Signals
Successful link confirms console symbols are resolved. Runtime should display `z` followed by `Hello World!\n`.
