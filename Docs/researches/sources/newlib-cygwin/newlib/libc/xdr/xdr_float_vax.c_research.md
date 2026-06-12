# Research: sources/newlib-cygwin/newlib/libc/xdr/xdr_float_vax.c

## Purpose
Implements XDR float/double conversion for VAX floating-point representation, translating between VAX layout and standard external representation.

## Important APIs/Data Structures
Exported/local functions or labels: `xdr_float`, `xdr_double`. Key macros/constants: `VAX_SNG_BIAS`, `IEEE_SNG_BIAS`, `VAX_DBL_BIAS`, `IEEE_DBL_BIAS`, `MASK`. Data structures touched: `named structs`, `XDR`.

## Control Flow
Encode paths decompose VAX words, adjust exponent/significand layout to XDR form, and write stream words; decode paths reverse the mapping into native VAX storage.

## Dependencies
RPC `<rpc/xdr.h>` stream operation table and `xdr_private.h` helpers.

## Integration Points
Integrated into the RPC/XDR library; callers use the exported `xdr_*` routines with an `XDR` stream backend.

## Risks
The conversion is bit-level and architecture-specific; off-by-one exponent handling, byte ordering, and special values can silently produce wrong numeric results.

## Test/Build Signals
Test signal: XDR round-trip and golden-wire-format tests for encode/decode/free paths, including allocation failure, unaligned buffers, endian conversion, and max-size rejection. Source footprint: 252 lines in the listed source file.
