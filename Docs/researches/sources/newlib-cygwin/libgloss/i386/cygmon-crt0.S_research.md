# Research: sources/newlib-cygwin/libgloss/i386/cygmon-crt0.S

## Purpose
i386 Cygmon startup code that clears BSS, registers destructors, collects arguments, calls `main`, and exits through libc. i386 Cygmon runtime support: startup, syscall macros, monitor-backed C library shims, and gprof-style profiling support.

## Important APIs/Data Structures
Primary functions/entry labels: `__start`. Local macros/constants: `_S2`, `_S1`, `SYM`.

## Control Flow
Startup flow begins at the exported start symbol, initializes stack/data/BSS and constructor hooks as required, prepares `argc`/`argv`/`environ` where supported, calls `main`, and routes the return value to `exit` or `_exit`.

## Dependencies
Depends on x86 inline assembly, Cygmon syscall numbers, `cygmon-syscall.h`, and standard newlib headers for errno, file status, time, and profiling data. Assembly syntax and register names are part of the target ABI, so assembler compatibility is a direct dependency.

## Integration Points
Built by `i386/Makefile.inc` into `cygmon-crt0.o`, `libcygmon.a`, and installed linker script data for Cygmon-hosted programs.

## Risks
Assembly changes are ABI-sensitive and can silently corrupt startup state, saved registers, or return paths.

## Test/Build Signals
The i386 build should produce `cygmon-crt0.o` and `libcygmon.a`; runtime smoke signals are successful Cygmon startup, syscalls, and optional gmon output.
