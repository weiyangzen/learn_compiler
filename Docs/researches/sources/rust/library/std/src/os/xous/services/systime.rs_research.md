# Research: sources/rust/library/std/src/os/xous/services/systime.rs

## Purpose
This file defines the Xous system time server command encoding and connection cache.

## Important APIs/Data Structures
`SystimeScalar::GetUtcTimeMs` encodes the realtime-clock request. `systime_server()` returns a cached connection to `"timeserverpublic"`.

## Control Flow
The scalar conversion maps `GetUtcTimeMs` to `[3, 0, 0, 0, 0]`. The server function reads a static cache, connects by fixed server address on miss, stores the connection ID, and returns it.

## Dependencies
It depends on `AtomicU32`, `Connection`, and Xous FFI `connect`.

## Integration Points
Xous time code can send the scalar command through `blocking_scalar` to retrieve UTC milliseconds from the time server.

## Risks
The opcode and server address are hard-coded protocol values. Missing service startup causes `unwrap()` panic during connection.

## Test/Build Signals
Runtime tests should verify connection, opcode response shape, and UTC millisecond monotonic/realtime expectations on Xous.
