# Research: sources/newlib-cygwin/include/coff/tic54x.h

## Purpose
`coff/tic54x.h` configures the shared TI COFF support for Texas Instruments TMS320C54x objects, including compatibility-oriented COFF1 output and C54x/C5x page-address conventions.

## Important APIs/Data Structures
Important macros include `TIC54X_TARGET_ID`, `TIC54XALGMAGIC`, `TIC5X_TARGET_ID`, `TI_TARGET_ID`, `OCTETS_PER_BYTE_POWER`, `HOWTO_BANK`, `TICOFF_TARGET_ARCH`, `TICOFF_DEFAULT_MAGIC`, `PG_PROG`, `PG_DATA`, `PG_IO`, `NEEDS_PAGE`, `PAGE_MASK`, `ADDR_MASK`, `PG_TO_FLAG`, and `FLAG_TO_PG`. The underlying record structures come from the included `coff/ti.h`.

## Control Flow
The header configures `ti.h` before inclusion. During symbol swap-in and swap-out, `ti.h` uses `NEEDS_PAGE` and `PAGE_MASK` so external symbols can carry program/data/I/O page information in the upper bits of a BFD address.

## Dependencies
It depends on `coff/ti.h`, BFD architecture constant `bfd_arch_tic54x`, and COFF storage class `C_EXT`.

## Integration Points
The page macros integrate with GDB remote memory access conventions and linker/disassembler consumers that need to distinguish program, data, and I/O spaces.

## Risks
Page flags share a 32-bit address with 16-bit or 23-bit target addresses. Masking errors can leak page bits into real addresses or strip them before debugger use. `TICOFF_DEFAULT_MAGIC` intentionally chooses COFF1 for compatibility, so changing it affects external tool interoperability.

## Test/Build Signals
Useful tests include C54x object round trips, external-symbol page encoding/decoding, preservation of 23-bit program addresses under `ADDR_MASK`, and compatibility checks with COFF1 readers.
