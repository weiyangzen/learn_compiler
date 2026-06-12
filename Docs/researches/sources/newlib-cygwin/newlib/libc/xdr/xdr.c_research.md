# Research: sources/newlib-cygwin/newlib/libc/xdr/xdr.c

## Purpose
Implements the generic XDR primitive codecs for scalar values, strings/opaque bytes, enums, discriminated unions, references, and utility free operations.

## Important APIs/Data Structures
Exported/local functions or labels: `xdr_free`, `xdr_void`, `xdr_int`, `xdr_u_int`, `xdr_long`, `xdr_u_long`, `xdr_int32_t`, `xdr_u_int32_t`, `xdr_uint32_t`, `xdr_short`, `xdr_u_short`, `xdr_int16_t`, plus 22 more. Key macros/constants: `XDR_FALSE`, `XDR_TRUE`, `LASTUNSIGNED`. Data structures touched: `named structs`, `XDR`.

## Control Flow
Each `xdr_*` routine switches on `xdrs->x_op` for encode/decode/free, uses the stream operation table (`XDR_GET*`, `XDR_PUT*`, `XDR_INLINE`), validates sizes/ranges, allocates on decode where required, and frees on `XDR_FREE`.

## Dependencies
headers `<stdlib.h>`, `<string.h>`, `<errno.h>`, `<rpc/types.h>`, `<rpc/xdr.h>`, `"xdr_private.h"`; RPC `<rpc/xdr.h>` stream operation table and `xdr_private.h` helpers.

## Integration Points
Integrated into the RPC/XDR library; callers use the exported `xdr_*` routines with an `XDR` stream backend.

## Risks
Correctness depends on 4-byte XDR alignment, host integer widths, network byte order, and strict size limits. Decode allocation failures set error state and must not leak partially decoded objects.

## Test/Build Signals
Test signal: XDR round-trip and golden-wire-format tests for encode/decode/free paths, including allocation failure, unaligned buffers, endian conversion, and max-size rejection. Source footprint: 1008 lines in the listed source file.
