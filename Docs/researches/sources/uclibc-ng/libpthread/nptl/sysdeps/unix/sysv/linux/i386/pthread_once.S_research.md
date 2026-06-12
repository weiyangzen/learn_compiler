# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/i386/pthread_once.S

## Purpose
- i386 assembly implementation of `pthread_once`, optimized around i386 atomic instructions and TLS/smp assumptions.

## Important APIs/Data Structures
- Exports the assembly entry for `__pthread_once`/`pthread_once` integration, with helper branches for slow path and wake/wait behavior.

## Control Flow
- Assembly fast path checks the once word, uses locked compare/exchange or UP/SMP-aware sequences, and delegates or loops for initialization and waiter handling.

## Dependencies
- Depends on i386 calling convention, `smp.h`, assembler macros, low-level futex support, and pthread private state values.

## Integration Points
- Selected by i386 `Makefile.arch` as `libpthread_linux_arch_SSRC`, replacing the C once implementation for that target.

## Risks
- Register convention, stack cleanup, or SMP locking errors create hard-to-debug data races or ABI breakage.

## Test/Build Signals
- Signals include i386 assembly build, pthread_once stress tests on UP/SMP configurations, and cancellation/waiter behavior checks.
