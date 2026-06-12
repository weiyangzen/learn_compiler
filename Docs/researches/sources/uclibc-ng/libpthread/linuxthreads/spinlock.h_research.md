# Research: sources/uclibc-ng/libpthread/linuxthreads/spinlock.h

## Purpose
Declares and inlines LinuxThreads synchronization primitives over architecture-specific atomic operations.

## Important APIs/Data Structures
Defines CAS dispatch helpers, optional `testandset via CAS`, `__pthread_init_lock`, `__pthread_trylock`, `alternate lock init/trylock`, `atomic_increment`, `atomic_decrement`, `and __pthread_set_own_extricate_if`.

## Control Flow
Compile-time branches select native CAS, runtime-tested CAS, or emulated CAS. Trylock checks fastlock status and atomically marks it held. Atomic increment/decrement loop with compare-and-swap. Extrication setup stores or clears the current thread's cancellation extrication hook, locking the descriptor when clearing to synchronize with `pthread_cancel`.

## Dependencies
Includes `<bits/initspin.h> and relies on pt-machine.h having defined atomic capabilities before inclusion. Uses pthread_descr`, `_pthread_fastlock`, `and pthread_atomic` from pthread internals.

## Integration Points
Included by most LinuxThreads implementation files. It is the public internal contract for `spinlock.c`.

## Risks
Header-level feature macros must match the active architecture. Mixing normal and alternate lock APIs on one lock is explicitly unsafe. Extrication synchronization is cancellation-sensitive.

## Test/Build Signals
Compile every architecture configuration for correct CAS macro selection. Run trylock, atomic counter, timed mutex, and cancellation tests that depend on extrication.
