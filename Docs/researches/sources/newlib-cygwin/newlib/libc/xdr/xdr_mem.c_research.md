# Research: sources/newlib-cygwin/newlib/libc/xdr/xdr_mem.c

## Purpose
Implements an XDR stream backend over an in-memory buffer, with aligned and unaligned operation tables.

## Important APIs/Data Structures
Exported/local functions or labels: `xdrmem_create`, `xdrmem_destroy`, `xdrmem_getlong_aligned`, `xdrmem_putlong_aligned`, `xdrmem_getlong_unaligned`, `xdrmem_putlong_unaligned`, `xdrmem_getbytes`, `xdrmem_putbytes`, `xdrmem_getpos`, `xdrmem_setpos`, `xdrmem_inline_aligned`, `xdrmem_inline_unaligned`, plus 4 more. Key macros/constants: `ntohl`, `htonl`. Data structures touched: `named structs`, `XDR`.

## Control Flow
`xdrmem_create` initializes `XDR` pointers and picks aligned or unaligned ops. Get/put routines check remaining bytes, convert 32-bit units with `ntohl`/`htonl`, move the private cursor, and implement byte, position, and inline access.

## Dependencies
headers `<sys/types.h>`, `<string.h>`, `<limits.h>`, `<rpc/types.h>`, `<rpc/xdr.h>`, `"xdr_private.h"`; RPC `<rpc/xdr.h>` stream operation table and `xdr_private.h` helpers.

## Integration Points
Integrated into the RPC/XDR library; callers use the exported `xdr_*` routines with an `XDR` stream backend.

## Risks
All operations share `u_int` positions, so very large buffers are not supported. Incorrect alignment selection or bounds checks would corrupt serialized data.

## Test/Build Signals
Test signal: XDR round-trip and golden-wire-format tests for encode/decode/free paths, including allocation failure, unaligned buffers, endian conversion, and max-size rejection. Source footprint: 303 lines in the listed source file.
