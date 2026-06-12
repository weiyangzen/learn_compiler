# Research: sources/newlib-cygwin/libgloss/i386/cygmon-gmon.h

## Purpose
Cygmon gprof constants and rounding macros used by the profiling runtime. i386 Cygmon runtime support: startup, syscall macros, monitor-backed C library shims, and gprof-style profiling support.

## Important APIs/Data Structures
Key macros/constants: `GMON_CYGMON_H`, `HISTFRACTION`, `HISTCOUNTER`, `HASHFRACTION`, `ARCDENSITY`, `MINARCS`, `ROUNDDOWN`, `ROUNDUP`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Depends on x86 inline assembly, Cygmon syscall numbers, `cygmon-syscall.h`, and standard newlib headers for errno, file status, time, and profiling data.

## Integration Points
Built by `i386/Makefile.inc` into `cygmon-crt0.o`, `libcygmon.a`, and installed linker script data for Cygmon-hosted programs. Consumers include sibling C/assembly files that need shared constants to match the monitor ABI.

## Risks
Main risk is semantic drift from the target monitor ABI or from newlib expectations for return values and exported symbol names.

## Test/Build Signals
The i386 build should produce `cygmon-crt0.o` and `libcygmon.a`; runtime smoke signals are successful Cygmon startup, syscalls, and optional gmon output.
