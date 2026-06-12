# Research: sources/newlib-cygwin/newlib/libc/xdr/xdr_float.c

## Purpose
Encodes and decodes XDR floating-point values for platforms whose native IEEE representation can be mapped directly through 32-bit and 64-bit words.

## Important APIs/Data Structures
Exported/local functions or labels: `xdr_float`, `xdr_double`. Key macros/constants: `XDR_FLOAT_C`. Data structures touched: `XDR`.

## Control Flow
The routines pack floats/doubles into integer words for encode, call XDR stream primitives, and reconstruct native values on decode while respecting stream operation mode.

## Dependencies
headers `<sys/types.h>`, `<rpc/types.h>`, `<rpc/xdr.h>`, `"xdr_private.h"`, `"xdr_float_vax.c"`; RPC `<rpc/xdr.h>` stream operation table and `xdr_private.h` helpers.

## Integration Points
Integrated into the RPC/XDR library; callers use the exported `xdr_*` routines with an `XDR` stream backend.

## Risks
Floating-point portability depends on native representation and endian handling. Non-IEEE or unusual word-order targets need the VAX-specific alternate file.

## Test/Build Signals
Test signal: XDR round-trip and golden-wire-format tests for encode/decode/free paths, including allocation failure, unaligned buffers, endian conversion, and max-size rejection. Source footprint: 131 lines in the listed source file.
