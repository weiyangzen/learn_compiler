# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/aarch64/bits/semaphore.h

## Purpose
Defines public pthread/semaphore API surface or ABI-visible opaque type layouts that applications and libc internals must agree on.

## Important APIs/data structures
Key macros/constants: `__SIZEOF_SEM_T`, `SEM_FAILED`.

## Control flow
The file is mostly declarations: consumers include it, the compiler enforces prototypes and opaque object sizes, and static initializers rely on exact field positions.

## Dependencies
Local includes/dependencies: none directly visible.

## Integration points
Included by public headers and ABI consumers; changes affect application binary compatibility and every implementation file casting opaque objects to internal forms.

## Risks
ABI and memory-ordering assumptions are architecture-sensitive; small layout or barrier changes can silently break thread startup or synchronization.

## Test/build signals
Build signals are header installation and ABI compile tests; runtime confidence comes from the pthread test suite using static initializers and opaque object sizes.
