# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/aarch64/createthread.c

## Purpose
Provides the architecture-neutral or architecture-wrapper thread creation path that maps pthread descriptors and attributes onto Linux `clone` semantics.

## Important APIs/data structures
Key macros/constants: `TLS_VALUE`.

## Control flow
Thread creation builds clone flags, optionally starts the child stopped for debugger/scheduling setup, increments the NPTL thread count before `clone`, installs TLS/TID pointers, applies affinity or scheduler attributes, reports create events, and releases the start lock.

## Dependencies
Local includes/dependencies: `sysdeps/pthread/createthread.c`.

## Integration points
Called from the higher-level `pthread_create` implementation after stack/descriptor setup; architecture wrappers can define `TLS_VALUE` or `ARCH_CLONE`.

## Risks
`clone` argument order, TLS pointer value, stopped-start handling, and scheduler cleanup are all kernel ABI dependent and hard to diagnose when wrong.

## Test/build signals
Build signal: this source should compile in the uClibc NPTL configuration that selects `aarch64`; runtime tests should create joinable/detached threads, inherited and explicit scheduling cases, affinity attributes, and debugger event paths where available.
