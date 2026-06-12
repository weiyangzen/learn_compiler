# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/riscv64/libc-tls.c

## Purpose
Connects the generic libc TLS initialization implementation to the riscv64 dynamic TLS constants by including the generic source after the local `dl-tls.h`.

## Important APIs/data structures
TLS data structures include the DTV representation and TCB header fields consumed through `THREAD_SELF`, `THREAD_GETMEM`, `and THREAD_SETMEM` style macros where defined.

## Control flow
There is little runtime control flow in headers; consumers expand macros to compute the current thread descriptor, DTV slots, stack/pointer guards, and global-scope flags. `libc-tls.c` delegates flow to the generic TLS initializer after including local constants.

## Dependencies
Local includes/dependencies: `sysdeps/generic/libc-tls.c`, `dl-tls.h`. It depends on the architecture TLS ABI and is consumed by both libc/NPTL and dynamic loader code.

## Integration points
Integrated by thread startup, dynamic TLS relocation, `THREAD_SELF` users, cancellation, errno/TSD access, and any architecture-specific `clone` setup for riscv64.

## Risks
ABI and memory-ordering assumptions are architecture-sensitive; small layout or barrier changes can silently break thread startup or synchronization.

## Test/build signals
Build signal: this source should compile in the uClibc NPTL configuration that selects `riscv64; runtime signals include successful thread creation`, `TLS variable access`, `errno` isolation, and dynamic TLS lookups.
