# Research: sources/newlib-cygwin/libgloss/iq2000/access.c

## Purpose
Provides the iq2000 access-permission syscall wrapper, matching newlib's expected exported symbol while translating to that target's monitor, trap, or fallback behavior. IQ2000 libgloss support, mostly thin C wrappers around the architecture syscall/trap interface plus startup and heap handling.

## Important APIs/Data Structures
Primary functions/entry labels: No explicit named symbols found; behavior is exposed through build inclusion or preprocessor expansion. Includes: `fcntl.h`, `sys/stat.h`, `unistd.h`.

## Control Flow
Control flow is intentionally narrow: the exported libc syscall symbol is entered, applies target-specific constants or minimal validation, invokes the monitor/trap/fallback behavior, and returns the target ABI result.

## Dependencies
Most files include `_ansi.h`, POSIX/newlib type headers, `trap.h`, and shared `syscall.h` numbers; `trap.c` supplies the inline assembly boundary. Direct includes in this file are `fcntl.h`, `sys/stat.h`, `unistd.h`.

## Integration Points
Built by `iq2000/Makefile.inc` into `crt0.o`, `sim.ld`, and `libeval.a`, giving newlib system calls a simulator/evaluation-board backend. This file specifically satisfies the newlib `access` syscall surface for that target or fallback library.

## Risks
Main risk is semantic drift from the target monitor ABI or from newlib expectations for return values and exported symbol names.

## Test/Build Signals
The IQ2000 fragment builds `crt0.o` and `libeval.a`; syscall wrappers are validated by simulator calls returning expected monitor results.
