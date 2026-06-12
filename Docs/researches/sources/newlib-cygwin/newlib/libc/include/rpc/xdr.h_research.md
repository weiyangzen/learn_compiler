# Research: sources/newlib-cygwin/newlib/libc/include/rpc/xdr.h

## Purpose
This header declares External Data Representation serialization primitives, stream operations, and stream constructors for memory, stdio, and record-oriented transports.

## Important APIs/data structures
It defines `enum xdr_op`, `XDR`, nested `struct xdr_ops` callbacks, `xdrproc_t`, `struct xdr_discrim`, and `struct netobj`. Macros dispatch stream operations such as `XDR_GETINT32`, `XDR_PUTINT32`, `XDR_GETBYTES`, `XDR_SETPOS`, `XDR_INLINE`, and `XDR_DESTROY`. It declares scalar XDR routines, array/string/union/pointer helpers, `xdr_sizeof`, `xdrmem_create`, `xdrstdio_create`, `xdrrec_create`, record helpers, and `xdr_free`.

## Control flow
Runtime behavior is callback-driven through `x_ops` based on `x_op` values `XDR_ENCODE`, `XDR_DECODE`, and `XDR_FREE`. Inline IXDR macros read and write 32-bit network-order units directly from aligned buffers.

## Dependencies
It includes `<_ansi.h>` and `<rpc/types.h>`. If `_STDIO_H_` is defined before inclusion, it also declares the stdio stream constructor using `FILE *`.

## Integration points
RPC protocol marshalling code builds type-specific `xdrproc_t` routines on top of these primitives. `machine/endian.h`-backed `htonl`/`ntohl` behavior is essential for IXDR macros.

## Risks
The header warns that inline long routines are broken on 64-bit platforms because XDR external units are 4 bytes. Buffer alignment and callback table correctness are critical.

## Test/build signals
Serialization round trips for scalars, arrays, strings, discriminated unions, pointers, memory streams, stdio streams, and record streams are key. 64-bit builds should avoid relying on inline long macros for full-width longs.
