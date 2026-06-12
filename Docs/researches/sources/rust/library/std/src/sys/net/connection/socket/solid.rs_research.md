# Research: sources/rust/library/std/src/sys/net/connection/socket/solid.rs

## Purpose
This file provides the SOLID ASP3 low-level `Socket` backend for the shared socket connection module.

## Important APIs/Data Structures
It defines `netc` as SOLID socket ABI bindings, `wrlen_t = size_t`, `IsMinusOne`, `cvt`, `cvt_gai`, `cvt_r`, `error_name`, `is_interrupted`, `decode_error_kind`, `init`, and `Socket(OwnedFd)`.

## Control Flow
`Socket::new` calls SOLID `socket` and wraps the fd. Connect timeout toggles nonblocking, attempts connect, then uses `select` with write/error fd sets and a timeval. Reads use `recv` into `BorrowedCursor`; UDP receives use `recvfrom`; vectored operations use SOLID `readv`/`writev` capped by `max_iov`. Options use shared `getsockopt`/`setsockopt`; unsupported keepalive returns the PAL unsupported error.

## Dependencies
It depends on SOLID ABI socket bindings, `OwnedFd` and SOLID fd traits, shared address conversion helpers, libc constants, `BorrowedBuf`, `BorrowedCursor`, `IoSlice`, `IoSliceMut`, and `Duration`.

## Integration Points
Compiled as the `solid` low-level socket module under `socket/mod.rs`. Its error helpers are also used by `sys/io/error/solid.rs` through PAL error mapping.

## Risks
SOLID error numbers are encoded relative to `SOLID_NET_ERR_BASE`, so mapping mistakes affect `ErrorKind`. Timeout conversion casts seconds into C longs and can overflow if not bounded; this file bounds some values but `connect_timeout` timeval construction is direct. Keepalive is unsupported.

## Test/Build Signals
SOLID target builds and socket integration tests are the primary signals. No local tests are present.
