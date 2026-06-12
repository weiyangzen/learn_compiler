# Research: sources/rust/library/std/src/os/windows/io/raw.rs

## Purpose
This file defines legacy raw Windows handle/socket aliases and conversion traits, plus implementations for files, stdio, network sockets, and anonymous pipes.

## Important APIs/Data Structures
`RawHandle` and `RawSocket` alias Windows raw types. Traits `AsRawHandle`, `FromRawHandle`, `IntoRawHandle`, `AsRawSocket`, `FromRawSocket`, and `IntoRawSocket` provide raw interop. Implementations cover `fs::File`, `io` stdio locks, `TcpStream`, `TcpListener`, `UdpSocket`, `PipeReader`, and `PipeWriter`.

## Control Flow
`GetStdHandle` results pass through `stdio_handle`, which maps `INVALID_HANDLE_VALUE` to null for detached-console consistency. Raw construction wraps handles/sockets into owned safe wrappers and sys types; raw extraction consumes inner objects and returns the primitive value.

## Dependencies
It depends on Windows raw aliases, `OwnedHandle`, `OwnedSocket`, `crate::sys::{fs, net, c}`, `fs`, `io`, and `net`.

## Integration Points
This is the compatibility layer for existing Windows FFI code. Newer strict ownership APIs in `handle.rs` and `socket.rs` build on the same raw traits.

## Risks
Raw conversion APIs are unsafe or ownership-sensitive. Losing an `IntoRaw*` return leaks resources; using `FromRaw*` with borrowed or invalid resources can double-close or corrupt ownership. Stdio handles may be null.

## Test/Build Signals
Windows std tests should exercise file/socket raw round trips and detached stdio behavior. Pipe APIs depend on the anonymous pipe feature gate.
