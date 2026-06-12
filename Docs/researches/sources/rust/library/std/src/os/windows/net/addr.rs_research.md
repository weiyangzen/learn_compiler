# Research: sources/rust/library/std/src/os/windows/net/addr.rs

## Purpose
This file implements Windows AF_UNIX socket address construction, validation, inspection, and formatting.

## Important APIs/Data Structures
`SocketAddr` stores a `SOCKADDR_UN` and length. `sockaddr_un` builds a native sockaddr from a UTF-8 path. `SocketAddr::from_pathname`, `as_pathname`, `is_unnamed`, `new`, and `from_parts` provide public and internal address conversions. `AddressKind` distinguishes unnamed, pathname, and abstract addresses.

## Control Flow
Path construction rejects non-UTF-8 paths and paths too long for `sun_path`, then copies bytes into a zeroed sockaddr. `SocketAddr::new` lets callers fill a sockaddr through `getsockname`/`getpeername`-style callbacks and validates family/length. Address decoding interprets zero length as unnamed, leading NUL as abstract, otherwise pathname.

## Dependencies
It depends on Windows C socket structs/constants, `ByteStr`, `OsStr`, `Path`, `mem`, `ptr`, and `cvt_nz`.

## Integration Points
`UnixStream` and `UnixListener` use this module to connect, bind, and report local/peer addresses for Windows Unix-domain sockets.

## Risks
Windows AF_UNIX path handling requires valid UTF-8 in this implementation, unlike arbitrary byte Unix paths. Unsafe byte reinterpretation and unchecked encoded-byte conversion rely on prior validation and sockaddr layout assumptions.

## Test/Build Signals
Tests should cover path length rejection, non-UTF-8 rejection, pathname round trips, unnamed addresses, and invalid family/length errors from sys calls.
