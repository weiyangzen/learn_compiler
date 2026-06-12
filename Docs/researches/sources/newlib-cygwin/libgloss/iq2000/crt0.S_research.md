# Research: sources/newlib-cygwin/libgloss/iq2000/crt0.S

## Purpose
Architecture startup assembly for this target family, responsible for reset/start entry, section initialization, and handoff to C runtime/main. IQ2000 libgloss support, mostly thin C wrappers around the architecture syscall/trap interface plus startup and heap handling.

## Important APIs/Data Structures
Primary functions/entry labels: `_start`, `__dso_handle`.

## Control Flow
Startup flow begins at the exported start symbol, initializes stack/data/BSS and constructor hooks as required, prepares `argc`/`argv`/`environ` where supported, calls `main`, and routes the return value to `exit` or `_exit`.

## Dependencies
Most files include `_ansi.h`, POSIX/newlib type headers, `trap.h`, and shared `syscall.h` numbers; `trap.c` supplies the inline assembly boundary. Assembly syntax and register names are part of the target ABI, so assembler compatibility is a direct dependency.

## Integration Points
Built by `iq2000/Makefile.inc` into `crt0.o`, `sim.ld`, and `libeval.a`, giving newlib system calls a simulator/evaluation-board backend.

## Risks
Assembly changes are ABI-sensitive and can silently corrupt startup state, saved registers, or return paths.

## Test/Build Signals
The IQ2000 fragment builds `crt0.o` and `libeval.a`; syscall wrappers are validated by simulator calls returning expected monitor results.
