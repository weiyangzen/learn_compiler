# Research: sources/newlib-cygwin/newlib/libc/xdr/xdr_array.c

## Purpose
Provides XDR support for counted variable arrays and fixed vectors by repeatedly applying caller-supplied element codecs.

## Important APIs/Data Structures
Exported/local functions or labels: `xdr_array`, `xdr_vector`. Key macros/constants: none detected. Data structures touched: `XDR`.

## Control Flow
`xdr_array` serializes the count, checks `maxsize` and multiplication overflow, allocates zeroed storage on decode, iterates elements with `elproc`, and frees storage during `XDR_FREE`; `xdr_vector` iterates a fixed static array.

## Dependencies
headers `<limits.h>`, `<stdlib.h>`, `<string.h>`, `<errno.h>`, `<rpc/types.h>`, `<rpc/xdr.h>`, `"xdr_private.h"`; RPC `<rpc/xdr.h>` stream operation table and `xdr_private.h` helpers.

## Integration Points
Integrated into the RPC/XDR library; callers use the exported `xdr_*` routines with an `XDR` stream backend.

## Risks
The critical risks are element-size overflow, partially decoded arrays when an element fails, and callback correctness for nested allocation/free behavior.

## Test/Build Signals
Test signal: XDR round-trip and golden-wire-format tests for encode/decode/free paths, including allocation failure, unaligned buffers, endian conversion, and max-size rejection. Source footprint: 159 lines in the listed source file.
