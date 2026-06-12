# Research: sources/newlib-cygwin/newlib/libc/xdr/xdr_rec.c

## Purpose
`xdr_rec.c` implements XDR streams over a TCP-like byte transport using Sun RPC record marking. It adds fragment headers, record boundaries, buffering, and optional nonblocking record assembly around caller-provided `readit` and `writeit` callbacks.

## Important APIs/Data Structures
The public entry point is `xdrrec_create`, which initializes an `XDR` handle with `xdrrec_ops`. Exported record helpers include `xdrrec_skiprecord`, `xdrrec_eof`, `xdrrec_endofrecord`, `__xdrrec_getrec`, and `__xdrrec_setnonblock`. The central private structure is `RECSTREAM`, carrying the TCP handle, read/write callbacks, aligned input/output buffers, fragment header pointers, current fragment byte count `fbtbc`, `last_frag`, and nonblocking state such as `in_haveheader`, `in_reclen`, `in_received`, and `in_maxrec`.

## Control Flow
`xdrrec_create` allocates and aligns buffers, stores callbacks, installs the XDR ops vector, and prepares the first outbound fragment header. Encode operations write network-order 32-bit units into `out_finger`, flushing via `flush_out` when the current fragment fills. Decode operations read from `in_finger` and consume `fbtbc`; if a fragment is exhausted they call `set_input_fragment`, which parses a 32-bit record-marking header. `xdrrec_endofrecord` marks the current fragment as last and either flushes immediately or starts a new fragment header in the local buffer. Nonblocking mode uses `__xdrrec_getrec` to accumulate a whole record before exposing it to ordinary decode operations.

## Dependencies
This file depends on `<rpc/types.h>`, `<rpc/xdr.h>`, `xdr_private.h`, memory helpers `mem_alloc`/`mem_free`, XDR byte-order helpers `xdr_ntohl`/`xdr_htonl`, POSIX `lseek`, and caller-provided read/write callbacks. It uses `RNDUP`, `BYTES_PER_XDR_UNIT`, and the `XDR`/`xdr_ops` contracts from the RPC XDR layer.

## Integration Points
The ops table connects the generic XDR API to record-stream implementations of get/put long, get/put int32, byte movement, positioning, inlining, and destruction. RPC-over-TCP code calls `xdrrec_endofrecord` to delimit outbound RPC messages and calls `xdrrec_skiprecord` before starting a fresh inbound record. Nonblocking server paths can call `__xdrrec_setnonblock` and poll `__xdrrec_getrec`.

## Risks
The code relies heavily on pointer arithmetic cast through integer types, so alignment and integer-width assumptions matter. `xdrrec_create` reports allocation failure through `errno` and a warning but cannot return failure directly. Nonblocking reallocation failures are not propagated by `__xdrrec_getrec` beyond later buffer-state consequences because the return of `realloc_stream` is ignored. Record length validation differs between blocking and nonblocking paths: blocking mode rejects only a zero header, while nonblocking mode enforces `in_maxrec`.

## Test/Build Signals
Useful tests should cover record fragmentation, end-of-record flushing, zero-length or invalid fragment headers, partial reads, write callback short writes, position rewinds inside buffers, and nonblocking records that arrive header-first or data-first across multiple calls. Build signals include successful compilation of the XDR libc objects and RPC tests that exercise TCP record streams.
