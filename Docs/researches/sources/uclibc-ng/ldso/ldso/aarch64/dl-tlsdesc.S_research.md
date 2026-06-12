# Research: sources/uclibc-ng/ldso/ldso/aarch64/dl-tlsdesc.S

## Purpose
Implements AArch64 TLS descriptor resolver entry points.

## Important APIs/Data Structures
Defines `_dl_tlsdesc_return` for static TLS descriptors and `_dl_tlsdesc_dynamic` for dynamic TLS descriptors under `SHARED`. Uses descriptor fields from `tlsdesc.h`, DTV layout constants from `tls.h`, and `__tls_get_addr` on the slow path.

## Control Flow
`_dl_tlsdesc_return` returns the descriptor argument. `_dl_tlsdesc_dynamic` reads the thread pointer, checks DTV generation and allocation state, computes a fast offset if available, otherwise saves caller-saved general and SIMD registers, calls `__tls_get_addr`, subtracts the thread pointer, restores registers, and returns.

## Dependencies
Depends on `sysdep.h`, `tls.h`, `tlsdesc.h`, `AArch64 thread pointer register tpidr_el0`, and CFI macros.

## Integration Points
Used by AArch64 relocation handling for `R_AARCH64_TLSDESC`; descriptors installed in `elfinterp.c` point to these entry functions.

## Risks
Register save/restore correctness is critical because these functions run inside compiler-generated TLS access sequences. Memory ordering via `ldar` protects descriptor initialization; weakening it risks races.

## Test/Build Signals
Runtime tests should cover static and dynamic TLS descriptor accesses, dlopen of TLS DSOs after thread creation, and SIMD-register preservation around TLS accesses.
