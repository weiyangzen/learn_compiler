# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/pthread/createthread.c

## Purpose
Provides the architecture-neutral or architecture-wrapper thread creation path that maps pthread descriptors and attributes onto Linux `clone` semantics.

## Important APIs/data structures
Functions present: `do_clone`, `create_thread. Key macros/constants: CLONE_SIGNAL`, `TLS_VALUE`, `ARCH_CLONE`.

## Control flow
Thread creation builds clone flags, optionally starts the child stopped for debugger/scheduling setup, increments the NPTL thread count before `clone`, installs TLS/TID pointers, applies affinity or scheduler attributes, reports create events, and releases the start lock.

## Dependencies
Local includes/dependencies: `sched.h`, `setjmp.h`, `signal.h`, `stdlib.h`, `atomic.h`, `ldsodefs.h`, `tls.h`, `bits/kernel-features.h`.

## Integration points
Called from the higher-level `pthread_create` implementation after stack/descriptor setup; architecture wrappers can define `TLS_VALUE` or `ARCH_CLONE`.

## Risks
`clone` argument order, TLS pointer value, stopped-start handling, and scheduler cleanup are all kernel ABI dependent and hard to diagnose when wrong.

## Test/build signals
Build signal: this source should compile in a native-thread uClibc NPTL build; runtime tests should create joinable/detached threads, inherited and explicit scheduling cases, affinity attributes, and debugger event paths where available.
