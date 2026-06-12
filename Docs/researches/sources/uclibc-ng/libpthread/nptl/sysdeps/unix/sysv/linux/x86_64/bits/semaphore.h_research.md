# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/x86_64/bits/semaphore.h

## Purpose
Defines the public `sem_t` storage shape and `SEM_FAILED` contract for the x86_64 Linux NPTL ABI.

## Important APIs/Data Structures
Exposes/implements no standalone runtime symbol. Key macros/constants include `__SIZEOF_SEM_T`, `SEM_FAILED`. Important data structure is `sem_t`, represented as aligned opaque storage sized for the architecture.

## Control Flow
The preprocessor exposes constants, typedefs, and unions; consumers include this header and compile against fixed sizes rather than executing runtime logic.

## Dependencies
Includes `<bits/wordsize.h>`. Defines or overrides `__SIZEOF_SEM_T`, `SEM_FAILED`.

## Integration Points
Installed or included as an architecture-specific public bits header consumed by pthread/semaphore clients and libc internals.

## Risks
Public ABI constants must not drift: changing sizes, alignment, or field ordering can break existing binaries and cross-architecture compatibility.

## Test/Build Signals
Build signals are header self-consistency, ABI size checks, and successful compilation of pthread/semaphore users for the target architecture.
