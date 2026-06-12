# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/sh/tls.h

## Purpose
Defines the sh thread-control-block and TLS access ABI used by NPTL, libc, and the dynamic loader.

## Important APIs/data structures
Key macros/constants: `_TLS_H`, `TLS_MULTIPLE_THREADS_IN_TCB`, `HAVE_TLS_SUPPORT`, `HAVE___THREAD`, `HAVE_TLS_MODEL_ATTRIBUTE`, `USE_TLS`, `TLS_INIT_TCB_SIZE`, `TLS_INIT_TCB_ALIGN`, `TLS_TCB_SIZE`, `TLS_PRE_TCB_SIZE`, `TLS_TCB_ALIGN`, `TLS_DTV_AT_TP. Visible types/structures: dtv`, `pthread. TLS data structures include the DTV representation and TCB header fields consumed through THREAD_SELF`, `THREAD_GETMEM`, `and THREAD_SETMEM` style macros where defined.

## Control flow
There is little runtime control flow in headers; consumers expand macros to compute the current thread descriptor, DTV slots, stack/pointer guards, and global-scope flags. `libc-tls.c` delegates flow to the generic TLS initializer after including local constants.

## Dependencies
Local includes/dependencies: `stdbool.h`, `stddef.h`, `stdint.h`, `stdlib.h`, `list.h`, `sysdep.h`, `bits/kernel-features.h`, `tcb-offsets.h`, `descr.h`. It depends on the architecture TLS ABI and is consumed by both libc/NPTL and dynamic loader code.

## Integration points
Integrated by thread startup, dynamic TLS relocation, `THREAD_SELF` users, cancellation, errno/TSD access, and any architecture-specific `clone` setup for sh.

## Risks
ABI and memory-ordering assumptions are architecture-sensitive; small layout or barrier changes can silently break thread startup or synchronization.

## Test/build signals
Build signal: this source should compile in the uClibc NPTL configuration that selects `sh; runtime signals include successful thread creation`, `TLS variable access`, `errno` isolation, and dynamic TLS lookups.
