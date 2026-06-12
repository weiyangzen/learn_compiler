# Research: sources/newlib-cygwin/newlib/libc/xdr/xdr_stdio.c

## Purpose
`xdr_stdio.c` implements an XDR backend over a C `FILE *`, allowing generic XDR encode/decode operations to read and write standard I/O streams.

## Important APIs/Data Structures
The public initializer is `xdrstdio_create(XDR *xdrs, FILE *file, enum xdr_op op)`. It installs `xdrstdio_ops`, whose methods handle 32-bit network-order integers, counted byte transfers, stream position get/set, destruction, and an unsupported inline operation.

## Control Flow
Create stores the `FILE *` in `x_private` and sets the requested operation mode. Get operations call `fread`, convert 32-bit values with `ntohl`, and return `FALSE` on short reads. Put operations convert with `htonl`, call `fwrite`, and return `FALSE` on short writes. Positioning uses `ftell` and `fseek`. Destroy flushes the stream but deliberately does not close it.

## Dependencies
This file depends on `<stdio.h>`, `<rpc/types.h>`, `<rpc/xdr.h>`, `xdr_private.h`, and XDR byte-order helpers. It uses the standard `FILE *` API and the shared XDR ops contract.

## Integration Points
Callers can wrap any already-open `FILE *` with an XDR handle for file-backed serialization. Ownership of the `FILE *` remains with the caller because `xdrstdio_destroy` only flushes.

## Risks
`ftell` errors are cast to `u_int`, so callers need to treat large or error positions carefully. Inline operations always return `NULL`, which may reduce performance compared with memory-backed XDR streams. This backend does no buffering beyond stdio and does not close the file on destroy.

## Test/Build Signals
Tests should encode then decode primitives and byte arrays through temporary files, verify network byte order, exercise `xdrstdio_setpos`, and confirm destroy flushes pending writes. Build signals include successful libc XDR compilation and file-based XDR regression tests.
