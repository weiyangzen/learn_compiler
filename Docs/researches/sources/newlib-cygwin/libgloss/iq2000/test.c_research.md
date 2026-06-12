# Research: sources/newlib-cygwin/libgloss/iq2000/test.c

## Purpose
Small target smoke test for the relevant libgloss port, exercising console output and basic runtime startup. IQ2000 libgloss support, mostly thin C wrappers around the architecture syscall/trap interface plus startup and heap handling.

## Important APIs/Data Structures
Primary functions/entry labels: `send_msg1`, `send_msg2`, `delay`, `main`. Includes: `stdio.h`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Most files include `_ansi.h`, POSIX/newlib type headers, `trap.h`, and shared `syscall.h` numbers; `trap.c` supplies the inline assembly boundary. Direct includes in this file are `stdio.h`.

## Integration Points
Built by `iq2000/Makefile.inc` into `crt0.o`, `sim.ld`, and `libeval.a`, giving newlib system calls a simulator/evaluation-board backend.

## Risks
Main risk is semantic drift from the target monitor ABI or from newlib expectations for return values and exported symbol names.

## Test/Build Signals
The IQ2000 fragment builds `crt0.o` and `libeval.a`; syscall wrappers are validated by simulator calls returning expected monitor results. This file itself is a smoke-test or sample application and should compile/link under the target BSP.
