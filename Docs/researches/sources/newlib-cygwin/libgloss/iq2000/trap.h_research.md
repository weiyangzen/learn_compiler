# Research: sources/newlib-cygwin/libgloss/iq2000/trap.h

## Purpose
IQ2000 convenience header mapping `TRAP0` calls to `__trap0` with shared syscall numbers. IQ2000 libgloss support, mostly thin C wrappers around the architecture syscall/trap interface plus startup and heap handling.

## Important APIs/Data Structures
Key macros/constants: `TRAP0`. Includes: `syscall.h`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Most files include `_ansi.h`, POSIX/newlib type headers, `trap.h`, and shared `syscall.h` numbers; `trap.c` supplies the inline assembly boundary. Direct includes in this file are `syscall.h`.

## Integration Points
Built by `iq2000/Makefile.inc` into `crt0.o`, `sim.ld`, and `libeval.a`, giving newlib system calls a simulator/evaluation-board backend. Consumers include sibling C/assembly files that need shared constants to match the monitor ABI.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly.

## Test/Build Signals
The IQ2000 fragment builds `crt0.o` and `libeval.a`; syscall wrappers are validated by simulator calls returning expected monitor results.
