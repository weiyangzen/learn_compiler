# Research: sources/newlib-cygwin/libgloss/iq2000/trap.c

## Purpose
IQ2000 trap boundary that moves syscall number/arguments into fixed registers and executes the `syscall` instruction. IQ2000 libgloss support, mostly thin C wrappers around the architecture syscall/trap interface plus startup and heap handling.

## Important APIs/Data Structures
Primary functions/entry labels: No explicit named symbols found; behavior is exposed through build inclusion or preprocessor expansion.

## Control Flow
The trap helper copies the syscall selector and three arguments into fixed IQ2000 registers with inline assembly, executes `syscall`, moves the return register into a C variable, and returns it to the wrapper.

## Dependencies
Most files include `_ansi.h`, POSIX/newlib type headers, `trap.h`, and shared `syscall.h` numbers; `trap.c` supplies the inline assembly boundary.

## Integration Points
Built by `iq2000/Makefile.inc` into `crt0.o`, `sim.ld`, and `libeval.a`, giving newlib system calls a simulator/evaluation-board backend.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly.

## Test/Build Signals
The IQ2000 fragment builds `crt0.o` and `libeval.a`; syscall wrappers are validated by simulator calls returning expected monitor results.
