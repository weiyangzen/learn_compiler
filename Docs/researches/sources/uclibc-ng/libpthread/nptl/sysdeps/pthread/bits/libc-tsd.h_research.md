# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/pthread/bits/libc-tsd.h

## Purpose
Supplies internal libc/NPTL helper macros or data structures for locking, thread-specific data, list linkage, allocation limits, stdio locks, or malloc integration.

## Important APIs/data structures
Key macros/constants: `_GENERIC_BITS_LIBC_TSD_H`, `__libc_tsd_define`, `__libc_tsd_address`, `__libc_tsd_get`, `__libc_tsd_set`.

## Control flow
Control flow is macro-expanded at call sites; depending on `_LIBC`, shared-library, or pthread availability macros, operations dispatch to low-level futex locks or pthread entry points.

## Dependencies
Local includes/dependencies: `tls.h`.

## Integration points
Included by libc, libpthread, malloc, stdio, and runtime-loader code that need thread-aware internal synchronization without exposing implementation details.

## Risks
Macro dispatch differs between libc, libpthread, rtld, and non-libc builds; a change can compile but alter locking behavior in only one build mode.

## Test/build signals
Build signal is successful preprocessing/compilation of this 68-line file in the relevant NPTL configuration; targeted runtime coverage depends on the caller subsystem described above.
