# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/riscv32/pthread_spin_lock.c

## Purpose
Provides the riscv32 implementation of `pthread_spin_lock.c` for POSIX spin locks. It is part of the NPTL sysdeps layer where lock word layout and atomic instructions are architecture-sensitive.

## Important APIs/data structures
Functions present: `pthread_spin_lock`. Key macros/constants: `SPIN_LOCK_READS_BETWEEN_CMPXCHG`. The ABI-visible lock object is `pthread_spinlock_t`, stored as an integer lock word with architecture-specific atomic acquire/release behavior.

## Control flow
The lock path repeatedly probes and atomically exchanges the lock word until acquisition succeeds, using architecture-specific pause/read loops to reduce bus contention.

## Dependencies
Local includes/dependencies: `atomic.h`, `pthreadP.h`.

## Integration points
Integrated through pthread symbol selection for riscv32 sysdeps; generic pthread spin init/destroy/unlock may pair with architecture lock/trylock overrides.

## Risks
ABI and memory-ordering assumptions are architecture-sensitive; small layout or barrier changes can silently break thread startup or synchronization.

## Test/build signals
Build signal: this source should compile in the uClibc NPTL configuration that selects `riscv32`; behavioral tests should cover uncontended lock/unlock, trylock busy return, and multi-thread contention.
