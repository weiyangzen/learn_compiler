# Research: sources/newlib-cygwin/libgloss/iq2000/sbrk.c

## Purpose
Provides the iq2000 heap-growth wrapper, matching newlib's expected exported symbol while translating to that target's monitor, trap, or fallback behavior. IQ2000 libgloss support, mostly thin C wrappers around the architecture syscall/trap interface plus startup and heap handling.

## Important APIs/Data Structures
Primary functions/entry labels: `_sbrk`. Includes: `_ansi.h`, `errno.h`, `sys/types.h`, `sys/stat.h`, `trap.h`.

## Control Flow
Control flow is intentionally narrow: the exported libc syscall symbol is entered, applies target-specific constants or minimal validation, invokes the monitor/trap/fallback behavior, and returns the target ABI result.

## Dependencies
Most files include `_ansi.h`, POSIX/newlib type headers, `trap.h`, and shared `syscall.h` numbers; `trap.c` supplies the inline assembly boundary. Direct includes in this file are `_ansi.h`, `errno.h`, `sys/types.h`, `sys/stat.h`, `trap.h`.

## Integration Points
Built by `iq2000/Makefile.inc` into `crt0.o`, `sim.ld`, and `libeval.a`, giving newlib system calls a simulator/evaluation-board backend. This file specifically satisfies the newlib `sbrk` syscall surface for that target or fallback library.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly. Heap pointers rely on linker symbols and have limited collision checking, so linker-script or memory-map changes are risky.

## Test/Build Signals
The IQ2000 fragment builds `crt0.o` and `libeval.a`; syscall wrappers are validated by simulator calls returning expected monitor results.
