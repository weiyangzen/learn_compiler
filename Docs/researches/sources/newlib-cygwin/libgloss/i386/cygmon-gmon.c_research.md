# Research: sources/newlib-cygwin/libgloss/i386/cygmon-gmon.c

## Purpose
Cygmon gprof runtime implementation for `monstartup`, `moncontrol`, `_mcount`, and profile data emission. i386 Cygmon runtime support: startup, syscall macros, monitor-backed C library shims, and gprof-style profiling support.

## Important APIs/Data Structures
Primary functions/entry labels: `moncontrol`, `monstartup`, `profil_write`, `_mcleanup`, `_mcount`, `done`, `out`, `overflow`. Local macros/constants: `DEBUG`, `SCALE_1_TO_1`, `MSG`, `TOLIMIT`. Includes: `stdio.h`, `fcntl.h`, `stdlib.h`, `string.h`, `unistd.h`, `cygmon-gmon.h`.

## Control Flow
`monstartup` allocates histogram and call-graph buffers with `sbrk`, `moncontrol` starts/stops profiling, `_mcount` records caller/callee arcs, and `_mcleanup` writes profile records before process exit.

## Dependencies
Depends on x86 inline assembly, Cygmon syscall numbers, `cygmon-syscall.h`, and standard newlib headers for errno, file status, time, and profiling data. Direct includes in this file are `stdio.h`, `fcntl.h`, `stdlib.h`, `string.h`, `unistd.h`, `cygmon-gmon.h`.

## Integration Points
Built by `i386/Makefile.inc` into `cygmon-crt0.o`, `libcygmon.a`, and installed linker script data for Cygmon-hosted programs.

## Risks
Heap pointers rely on linker symbols and have limited collision checking, so linker-script or memory-map changes are risky.

## Test/Build Signals
The i386 build should produce `cygmon-crt0.o` and `libcygmon.a`; runtime smoke signals are successful Cygmon startup, syscalls, and optional gmon output.
