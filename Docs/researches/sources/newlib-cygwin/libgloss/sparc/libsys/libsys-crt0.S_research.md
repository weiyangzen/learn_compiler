# Research: sources/newlib-cygwin/libgloss/sparc/libsys/libsys-crt0.S

## Purpose
This file is the SPARC libsys C runtime entry point for OS-hosted environments, including 32-bit and 64-bit pointer layouts.

## Important APIs/Data Structures
It exports private `start`, references `main`, `exit`, `_exit`, and `environ`, and uses `TARGET_PTR_SIZE`, `SYS_exit`, and `SYSCALL_TRAP` macros.

## Control Flow
Startup clears `%fp` and `%g4`, detects stack bias, computes `argc`, `argv`, and `envp` from the initial stack according to pointer size, stores `environ`, restores the stack bias before calling `main`, then calls `exit`, `_exit`, and finally raw `SYS_exit` as fallbacks before an illegal instruction.

## Dependencies
It includes `syscallasm.h` and depends on the OS-provided initial stack layout described in the comments.

## Integration Points
This is installed with `libsys.a` and supplies the entry object for programs using the SPARC libsys syscall layer.

## Risks
The code has documented FIXME assumptions around stack reserved words, medium/anywhere data base `%g4`, and atexit hook handling. Stack-bias detection is runtime-sensitive.

## Test/Build Signals
Build signals are assembly for `TARGET_PTR_SIZE` 32 and 64. Runtime checks should validate argument, environment, stack-bias, `main` return, and fallback exit behavior.
