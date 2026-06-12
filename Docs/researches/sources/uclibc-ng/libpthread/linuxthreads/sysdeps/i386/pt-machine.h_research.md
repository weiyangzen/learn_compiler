# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/i386/pt-machine.h

## Purpose
Provides i386 LinuxThreads machine primitives for stack discovery, atomic test-and-set/CAS, busy-wait hints, and optional LDT/TLS thread-self support.

## Important APIs/Data Structures
Declares or defines `testandset`, `__compare_and_swap`, `CURRENT_STACK_FRAME`, `HAS_COMPARE_AND_SWAP`, `BUSY_WAIT_NOP`, `compare_and_swap_is_available`, and optionally `TEST_FOR_COMPARE_AND_SWAP`. It may include `useldt.h`.

## Control Flow
For capable compiler/CPU combinations, inline x86 assembly implements locked exchange/CAS. Some configurations test CAS availability at runtime and choose native or emulated paths.

## Dependencies
Includes `<features.h>` and conditionally `useldt.h` when LDT assumptions are enabled. Depends on x86 instruction availability and kernel thread-area support for related headers.

## Integration Points
`pthread.c` probes CAS with `compare_and_swap_is_available`; `spinlock.h` uses CAS feature macros; `useldt.h` provides descriptor access when included.

## Risks
Runtime CAS detection and LDT/TLS setup are historically fragile across old i386 CPUs and kernels. Wrong feature selection can crash early thread startup or make locks non-atomic.

## Test/Build Signals
Test i386 builds on CAS-capable and fallback configurations, with thread creation, TLS/LDT setup, and high-contention mutex tests.
