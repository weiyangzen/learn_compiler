# Research: sources/uclibc-ng/ldso/ldso/nds32/dl-tlsdesc.S

## Purpose
Implements NDS32 TLS descriptor resolver routines used by dynamic TLS relocations.

## Important APIs and Data Structures
Exports `_dl_tlsdesc_return` and `_dl_tlsdesc_dynamic`. Uses `struct tlsdesc` from `tlsdesc.h` and TLS state from `<tls.h>`.

## Control Flow
`_dl_tlsdesc_return` provides the fast return path for already-resolved descriptors. `_dl_tlsdesc_dynamic` computes the TLS offset for dynamically resolved descriptors, using descriptor arguments and current thread-pointer/DTV state.

## Dependencies
Depends on `<sysdep.h>`, `<tls.h>`, `tlsdesc.h`, `NDS32 calling conventions`, `and loader TLS descriptor allocation from elfinterp.c`.

## Integration Points
Paired with `R_NDS32_TLS_DESC` handling in `nds32/elfinterp.c`, where descriptors are initialized to point at these resolver routines.

## Risks
TLS descriptor code is highly calling-convention-sensitive and runs in application TLS access paths. Any clobber or offset error breaks TLS reads and writes.

## Test and Build Signals
Build with TLS descriptor support and run NDS32 programs using dynamic TLS variables from shared libraries. Repeated TLS accesses should use the optimized descriptor path.
