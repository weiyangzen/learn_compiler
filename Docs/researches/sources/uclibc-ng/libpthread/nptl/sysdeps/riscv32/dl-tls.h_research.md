# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/riscv32/dl-tls.h

## Purpose
Defines dynamic-loader TLS address conventions for riscv32, including DTV offsets and `__tls_get_addr` glue used by generated TLS access sequences.

## Important APIs/data structures
Key macros/constants: `TLS_TP_OFFSET`, `TLS_DTV_OFFSET`, `GET_ADDR_OFFSET`, `__TLS_GET_ADDR`, `TLS_DTV_UNALLOCATED. TLS data structures include the DTV representation and TCB header fields consumed through THREAD_SELF`, `THREAD_GETMEM`, `and THREAD_SETMEM` style macros where defined.

## Control flow
There is little runtime control flow in headers; consumers expand macros to compute the current thread descriptor, DTV slots, stack/pointer guards, and global-scope flags. `libc-tls.c` delegates flow to the generic TLS initializer after including local constants.

## Dependencies
Local includes/dependencies: none directly visible. It depends on the architecture TLS ABI and is consumed by both libc/NPTL and dynamic loader code.

## Integration points
Integrated by thread startup, dynamic TLS relocation, `THREAD_SELF` users, cancellation, errno/TSD access, and any architecture-specific `clone` setup for riscv32.

## Risks
ABI and memory-ordering assumptions are architecture-sensitive; small layout or barrier changes can silently break thread startup or synchronization.

## Test/build signals
Build signal: this source should compile in the uClibc NPTL configuration that selects `riscv32; runtime signals include successful thread creation`, `TLS variable access`, `errno` isolation, and dynamic TLS lookups.
