# Research: sources/rust/library/std/src/os/xous/services/log.rs

## Purpose
This file defines Xous log server message encodings and connection caching.

## Important APIs/Data Structures
`LogScalar` encodes panic lifecycle and panic message chunks into five scalar words. `LogLend` defines standard output and error lend opcodes. `log_server()` caches a connection to `"xous-log-server "`.

## Control Flow
`group_or_null` packs up to `size_of::<usize>()` bytes from a slice offset into a little-endian `usize`, zero-padding missing bytes. `LogScalar::into` emits opcode `1000` for panic start or `1100 + len` with up to four packed words for message chunks. `log_server` lazily connects and caches.

## Dependencies
It depends on `AtomicU32`, `Connection`, and Xous FFI `connect`.

## Integration Points
Std panic and output paths on Xous use this module to send log data to the console/log service.

## Risks
Only four machine words of message data fit in one scalar append message; callers must chunk longer data correctly. The log server name includes a trailing space and must match the service exactly.

## Test/Build Signals
Tests should validate byte packing on 32-bit and 64-bit targets, panic message chunk encoding, stdout/stderr lend opcode values, and log server cache behavior.
