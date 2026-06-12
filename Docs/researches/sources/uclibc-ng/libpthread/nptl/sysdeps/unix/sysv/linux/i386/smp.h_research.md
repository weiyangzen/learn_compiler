# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/i386/smp.h

## Purpose
- i386 SMP support header used by low-level assembly/atomic paths to choose lock-prefixed instructions or UP alternatives.

## Important APIs/Data Structures
- Defines SMP-related macros and data hooks consumed by i386 pthread assembly such as `pthread_once.S`.

## Control Flow
- Header-only; assembly/C code expands macros based on build/runtime SMP assumptions.

## Dependencies
- Depends on i386 processor conventions and assembler preprocessor usage.

## Integration Points
- Supports i386 synchronization correctness in libpthread assembly fast paths.

## Risks
- Wrong SMP detection or missing lock prefixes causes races on multiprocessor systems; overuse can hurt uniprocessor performance.

## Test/Build Signals
- Signals include i386 UP/SMP builds and pthread_once/mutex stress tests on multiprocessor kernels.
