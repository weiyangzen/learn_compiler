# Research: sources/newlib-cygwin/libgloss/m68k/cpu32bug.S

## Purpose

Provides CPU32BUG monitor glue for program exit and serial/debug I/O.

## Important APIs and Data Structures

Exports `_exit`, `outln`, `outbyte`, `putDebugChar`, `inbyte`, `getDebugChar`, and `havebyte`. Uses `trap #15` with command words from `cpu32bug.h`.

## Control Flow

Each routine sets up any required stack frame or argument bytes, issues `trap #15`, places the monitor command word immediately afterward, then returns monitor results in `d0` where needed. `_exit` uses the `RETURN` monitor command.

## Dependencies

Depends on `asm.h`, CPU32BUG monitor trap ABI, and constants in `cpu32bug.h`.

## Integration Points

Included in BCC/MVME-style BSP archives by `Makefile.in`; `mvme-stub.c` can use the debug char aliases.

## Risks

Running outside the monitor makes trap #15 undefined. Argument placement on the stack is ABI-sensitive.

## Test and Build Signals

Signals include monitor console input/output working and `_exit` returning control to CPU32BUG.
