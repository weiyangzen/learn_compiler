# Research: sources/rust/library/std/src/os/xous/services/net.rs

## Purpose
This file defines Xous network server opcodes and connection caching for std networking operations.

## Important APIs/Data Structures
`NetBlockingScalar` represents scalar network commands such as TTL/nodelay get/set, close, and TCP shutdown. `NetLendMut` represents lending commands for connect, transmit, receive/peek, address lookup, UDP bind/RX/TX, TCP listen, and accept. `net_server()` returns a cached network server connection.

## Control Flow
`Into<usize>` for `NetLendMut` encodes the base opcode plus fd in the upper bits and a blocking flag for TCP peek/RX. `Into<[usize; 5]>` for `NetBlockingScalar` encodes opcode/fd in word 0 and command-specific arguments in later words. `net_server` lazily connects to `"_Middleware Network Server_"`.

## Dependencies
It depends on `AtomicU32`, `Connection`, `services::connect`, and `crate::net::Shutdown`.

## Integration Points
The Xous std networking backend uses these encodings with generic FFI scalar/lend calls to implement TCP and UDP operations.

## Risks
Opcode packing is ABI-sensitive; changing fd width or bit positions would break the server protocol. Some scalar encodings use the fifth word to distinguish TCP versus UDP TTL behavior, which must stay in sync with the server.

## Test/Build Signals
Tests should validate each opcode encoding and end-to-end TCP/UDP operations against the Xous network server, including blocking/nonblocking receive paths and shutdown mapping.
