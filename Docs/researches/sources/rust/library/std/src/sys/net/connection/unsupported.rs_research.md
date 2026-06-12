# Research: sources/rust/library/std/src/sys/net/connection/unsupported.rs

## Purpose
Provides a complete `std::net` backend shape for targets with no networking support.

## Important APIs/Data Structures
Defines uninhabited `TcpStream(!)`, `TcpListener(!)`, `UdpSocket(!)`, and `LookupHost(!)` types. All constructors return `crate::sys::unsupported()`, while methods on existing values use the impossible `self.0` path. Debug and iterator implementations also rely on the uninhabited field.

## Control Flow
No runtime networking control flow exists. Public constructors and `lookup_host` return an unsupported error. Methods that require an instance are unreachable because no instance can be constructed safely.

## Dependencies
Depends on shared IO, formatting, `SocketAddr`, `ToSocketAddrs`, multicast address types, `Duration`, and `crate::sys::unsupported`.

## Integration Points
Selected by target cfgs when no platform-specific connection backend exists. It preserves the API names required by the shared `std::net` layer without linking any OS networking facilities.

## Risks
The key risk is accidentally making these uninhabited types constructible, which would expose `self.0` unreachable code paths. Another integration risk is adding a new required `std::net` method elsewhere without mirroring it here, causing unsupported targets to fail compilation.

## Test/Build Signals
Unsupported-target builds are the primary signal. API parity can be checked by compiling the standard library for a backend that selects this file and by tests that expect constructors to return `Unsupported`.
