# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/powerpc/tls.h

## Purpose
Defines the powerpc thread-control-block and TLS access ABI used by NPTL, libc, and the dynamic loader.

## Important APIs/data structures
Key macros/constants: `_TLS_H`, `HAVE_TLS_SUPPORT`, `HAVE_TLS_MODEL_ATTRIBUTE`, `HAVE___THREAD`, `USE_TLS`, `TLS_DTV_AT_TP`, `TLS_MULTIPLE_THREADS_IN_TCB`, `TLS_INIT_TCB_SIZE`, `TLS_INIT_TCB_ALIGN`, `TLS_TCB_SIZE`, `TLS_TCB_ALIGN`, `TLS_PRE_TCB_SIZE. Visible types/structures: dtv. TLS data structures include the DTV representation and TCB header fields consumed through THREAD_SELF`, `THREAD_GETMEM`, `and THREAD_SETMEM` style macros where defined.

## Control flow
There is little runtime control flow in headers; consumers expand macros to compute the current thread descriptor, DTV slots, stack/pointer guards, and global-scope flags. `libc-tls.c` delegates flow to the generic TLS initializer after including local constants.

## Dependencies
Local includes/dependencies: `stdbool.h`, `stddef.h`, `stdint.h`, `tcb-offsets.h`, `sysdep.h`, `../../descr.h`. It depends on the architecture TLS ABI and is consumed by both libc/NPTL and dynamic loader code.

## Integration points
Integrated by thread startup, dynamic TLS relocation, `THREAD_SELF` users, cancellation, errno/TSD access, and any architecture-specific `clone` setup for powerpc.

## Risks
ABI and memory-ordering assumptions are architecture-sensitive; small layout or barrier changes can silently break thread startup or synchronization.

## Test/build signals
Build signal: this source should compile in the uClibc NPTL configuration that selects `powerpc; runtime signals include successful thread creation`, `TLS variable access`, `errno` isolation, and dynamic TLS lookups.
