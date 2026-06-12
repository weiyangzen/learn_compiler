# Research: sources/newlib-cygwin/libgloss/i386/cygmon-salib.c

## Purpose
Cygmon syscall and libc shim layer, mapping newlib file/time/process calls to Cygmon monitor syscalls. i386 Cygmon runtime support: startup, syscall macros, monitor-backed C library shims, and gprof-style profiling support.

## Important APIs/Data Structures
Primary functions/entry labels: `read`, `open`, `isatty`, `sbrk`, `_exit`, `fstat`, `lseek`, `getpid`, `clock`, `__do_global_ctors`, `__do_global_dtors`. Includes: `fcntl.h`, `stdlib.h`, `cygmon-syscall.h`, `sys/time.h`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Depends on x86 inline assembly, Cygmon syscall numbers, `cygmon-syscall.h`, and standard newlib headers for errno, file status, time, and profiling data. Direct includes in this file are `fcntl.h`, `stdlib.h`, `cygmon-syscall.h`, `sys/time.h`.

## Integration Points
Built by `i386/Makefile.inc` into `cygmon-crt0.o`, `libcygmon.a`, and installed linker script data for Cygmon-hosted programs.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly. Heap pointers rely on linker symbols and have limited collision checking, so linker-script or memory-map changes are risky.

## Test/Build Signals
The i386 build should produce `cygmon-crt0.o` and `libcygmon.a`; runtime smoke signals are successful Cygmon startup, syscalls, and optional gmon output.
