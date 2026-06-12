# Research: sources/newlib-cygwin/newlib/libc/xdr/xdr_sizeof.c

## Purpose
`xdr_sizeof.c` computes how many bytes an object would occupy when serialized by a supplied XDR procedure, without producing an actual external byte stream.

## Important APIs/Data Structures
The public API is `xdr_sizeof(xdrproc_t func, void *data)`. It constructs a temporary `XDR` object with custom `xdr_ops` whose put methods increment `x_handy`. `x_inline` optionally allocates a scratch buffer for callers that write directly into inline XDR space.

## Control Flow
`xdr_sizeof` initializes an encode-mode XDR handle and installs counting operations. `x_putlong`, `x_putint32`, and `x_putbytes` increment `x_handy` by the serialized byte count. Unsupported read and set-position operations point at `harmless`, which returns false. After invoking the supplied XDR function, the function frees any inline scratch buffer and returns `x_handy` on success or `0` on failure.

## Dependencies
This file depends on `<rpc/types.h>`, `<rpc/xdr.h>`, `xdr_private.h`, `BYTES_PER_XDR_UNIT`, `mem_alloc`, and `mem_free`. It follows the generic `XDR` and `xdr_ops` interface.

## Integration Points
Any XDR serializer can be passed to `xdr_sizeof` before allocation or transport buffer sizing. The implementation relies on serializers using the XDR ops abstraction consistently, including inline paths.

## Risks
The scratch buffer is freed with `sizeof(xdrs->x_private)` rather than the allocated byte count, matching existing code but risky if `mem_free` depends on exact sizes. Size accumulation uses `u_int`-sized fields inside `XDR`, so very large serialized objects can overflow. `0` represents both failure and a legitimately empty encoding.

## Test/Build Signals
Tests should compare `xdr_sizeof` against actual encoded lengths for primitives, arrays, strings, structs, and serializers that use `XDR_INLINE`. Build coverage comes from compiling XDR libc support and any RPC code that precomputes serialized sizes.
