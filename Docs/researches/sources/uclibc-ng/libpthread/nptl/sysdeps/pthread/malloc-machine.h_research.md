# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/pthread/malloc-machine.h

## Purpose
Supplies internal libc/NPTL helper macros or data structures for locking, thread-specific data, list linkage, allocation limits, stdio locks, or malloc integration.

## Important APIs/data structures
Key macros/constants: `_MALLOC_MACHINE_H`, `mutex_init`, `mutex_lock`, `mutex_trylock`, `mutex_unlock`, `ATFORK_MEM`, `thread_atfork`, `tsd_key_create`, `tsd_setspecific`, `tsd_getspecific. Visible types/structures: int`.

## Control flow
Control flow is macro-expanded at call sites; depending on `_LIBC`, shared-library, or pthread availability macros, operations dispatch to low-level futex locks or pthread entry points.

## Dependencies
Local includes/dependencies: `atomic.h`, `bits/libc-lock.h`, `fork.h`, `bits/libc-tsd.h`, `sysdeps/generic/malloc-machine.h`.

## Integration points
Included by libc, libpthread, malloc, stdio, and runtime-loader code that need thread-aware internal synchronization without exposing implementation details.

## Risks
Macro dispatch differs between libc, libpthread, rtld, and non-libc builds; a change can compile but alter locking behavior in only one build mode.

## Test/build signals
Build signal is successful preprocessing/compilation of this 72-line file in the relevant NPTL configuration; targeted runtime coverage depends on the caller subsystem described above.
