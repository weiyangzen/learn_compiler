# Research: sources/rust/library/std/src/net/tcp.rs

## Purpose
This file defines the public `std::net` TCP wrappers: `TcpStream`, `TcpListener`, borrowed/owned incoming iterators, I/O trait implementations, socket option methods, and internal conversions to platform networking types.

## Important APIs and Data Structures
- `pub struct TcpStream(net_imp::TcpStream)` wraps a platform TCP stream.
- `pub struct TcpListener(net_imp::TcpListener)` wraps a platform TCP listener.
- `pub struct Incoming<'a>` borrows a listener and repeatedly accepts streams.
- Unstable `pub struct IntoIncoming` owns a listener and repeatedly accepts streams.
- `TcpStream` methods include `connect`, `connect_timeout`, `peer_addr`, `local_addr`, `shutdown`, `try_clone`, read/write timeout getters/setters, `peek`, unstable linger/keepalive methods, `set_nodelay`, `nodelay`, `set_ttl`, `ttl`, `take_error`, and `set_nonblocking`.
- `TcpListener` methods include `bind`, `local_addr`, `try_clone`, `accept`, `incoming`, unstable `into_incoming`, TTL options, deprecated IPv6-only options, `take_error`, and `set_nonblocking`.

## Control Flow
Most methods delegate directly to `crate::sys::net` and wrap or unwrap platform handles. `TcpStream::connect` and `TcpListener::bind` accept `ToSocketAddrs` implementors and rely on the lower layer to try resolved addresses. `accept` maps a platform stream/address pair into `(TcpStream, SocketAddr)`. Both incoming iterators implement `next` by calling `accept` and always returning `Some(result)`, making them conceptually infinite. `Read` and `Write` impls for owned and borrowed streams delegate to the inner stream, while `flush` is a no-op because TCP writes are handed to the OS.

## Dependencies
The file depends on `crate::sys::{net as net_imp, AsInner, FromInner, IntoInner}`, `crate::net::{Shutdown, SocketAddr, ToSocketAddrs}`, `crate::io` traits and buffer types, `crate::time::Duration`, `crate::fmt`, and `crate::iter::FusedIterator`. Tests are conditionally included for targets with supported networking.

## Integration Points
`net/mod.rs` re-exports `TcpStream`, `TcpListener`, `Incoming`, and unstable `IntoIncoming`. Platform-specific raw descriptor/socket conversions live in OS modules but rely on the `AsInner`/`FromInner`/`IntoInner` implementations here. All user-facing TCP networking in `std` flows through these wrappers before reaching `sys::net`.

## Risks
- Behavior is heavily platform-dependent: timeouts, nonblocking errors, shutdown idempotence, linger, keepalive, close-on-exec, and socket options differ by OS.
- Infinite incoming iterators never return `None`, so user code must handle repeated errors explicitly.
- `connect_timeout` rejects zero durations in lower layers and is not a single syscall; regressions can affect blocking/nonblocking state.
- Delegation must preserve public stability and exact error propagation from platform implementations.
- Deprecated `only_v6` APIs remain for compatibility even though the option must be set before bind.

## Test/Build Signals
Local tests are included through a target-gated `mod tests` not listed in this work item. Broader signals include standard library networking tests for connection establishment, listener acceptance, socket options, nonblocking mode, timeout behavior, raw handle conversions, and rustdoc examples marked `no_run`.
