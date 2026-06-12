# Research: sources/newlib-cygwin/libgloss/iq2000/lseek.c

## Purpose
Provides the iq2000 seek-position wrapper, matching newlib's expected exported symbol while translating to that target's monitor, trap, or fallback behavior. IQ2000 libgloss support, mostly thin C wrappers around the architecture syscall/trap interface plus startup and heap handling.

## Important APIs/Data Structures
Primary functions/entry labels: `_lseek`. Trap/syscall services used: `SYS_lseek`. Includes: `_ansi.h`, `sys/types.h`, `sys/stat.h`, `sys/unistd.h`, `trap.h`.

## Control Flow
The wrapper receives the newlib-facing call, forwards arguments through `TRAP0(SYS_lseek, ...)`, and returns the monitor result directly; error translation is left to the trap/monitor contract unless local errno handling is present.

## Dependencies
Most files include `_ansi.h`, POSIX/newlib type headers, `trap.h`, and shared `syscall.h` numbers; `trap.c` supplies the inline assembly boundary. Direct includes in this file are `_ansi.h`, `sys/types.h`, `sys/stat.h`, `sys/unistd.h`, `trap.h`.

## Integration Points
Built by `iq2000/Makefile.inc` into `crt0.o`, `sim.ld`, and `libeval.a`, giving newlib system calls a simulator/evaluation-board backend. This file specifically satisfies the newlib `lseek` syscall surface for that target or fallback library.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly.

## Test/Build Signals
The IQ2000 fragment builds `crt0.o` and `libeval.a`; syscall wrappers are validated by simulator calls returning expected monitor results.
