# Research: sources/rust/library/std/src/net/mod.rs

## Purpose
This file is the public module root for `std::net`. It documents standard networking primitives, re-exports address/TCP/UDP/hostname APIs, declares internal submodules, and defines the `Shutdown` enum used by `TcpStream::shutdown`.

## Important APIs and Data Structures
- Re-exports `AddrParseError`, `IpAddr`, `Ipv4Addr`, `Ipv6Addr`, `Ipv6MulticastScope`, `SocketAddr`, `SocketAddrV4`, `SocketAddrV6`, `ToSocketAddrs`, `TcpStream`, `TcpListener`, `Incoming`, unstable `IntoIncoming`, `UdpSocket`, and unstable `hostname`.
- Declares internal modules `hostname`, `ip_addr`, `socket_addr`, `tcp`, test-only `test`, and `udp`.
- Defines stable enum `Shutdown` with variants `Read`, `Write`, and `Both`.

## Control Flow
There is no runtime control flow beyond enum use by callers. Module initialization is compile-time: re-export selected items, make implementation modules available, and expose `Shutdown` as an argument type for TCP shutdown behavior.

## Dependencies
The module depends on `core::net` for parsing/address types and on sibling modules for hostname, socket address conversion, TCP, and UDP. Public docs link to `crate::io::Read`, `crate::io::Write`, and networking types.

## Integration Points
This file is the main integration point for networking under `std`. `lib.rs` exposes it as `pub mod net`; downstream code imports all stable networking APIs through this module. `tcp.rs` imports `Shutdown`, `SocketAddr`, and `ToSocketAddrs` from here.

## Risks
- Re-export stability and feature gates must remain consistent with the underlying items.
- Public documentation promises around close-on-exec behavior and shutdown semantics need to match platform implementations.
- Adding or removing module exports affects the user-visible `std::net` API surface.

## Test/Build Signals
Signals include successful compilation of `std::net`, tests in sibling modules, and rustdoc link checks for module-level documentation. `Shutdown` behavior is indirectly tested through TCP stream shutdown tests outside this listed subset.
