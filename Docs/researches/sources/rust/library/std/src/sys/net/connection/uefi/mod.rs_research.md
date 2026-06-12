# Research: sources/rust/library/std/src/sys/net/connection/uefi/mod.rs

## Purpose
Implements the public `std::net` facade for UEFI. It supports TCP over the firmware TCP4 protocol and leaves UDP, DNS, duplication, shutdown, and most socket options unsupported.

## Important APIs/Data Structures
`TcpStream` wraps `tcp::Tcp` and tracks read/write timeout values in `Arc<Mutex<Option<Duration>>>`. `TcpListener` wraps `tcp::Tcp`. `UdpSocket(!)` and `LookupHost(!)` are uninhabited unsupported stubs.

## Control Flow
`TcpStream::connect` uses `each_addr` and delegates to `tcp::Tcp::connect`; `connect_timeout` passes a timeout to the backend. Read and write methods query the stored timeout and call scalar or vectored backend methods. `TcpListener::bind` delegates to `tcp::Tcp::bind`, and `accept` wraps the accepted backend TCP handle as a new stream after reading the peer address.

## Dependencies
Depends on `tcp.rs`, `tcp4.rs`, `each_addr`, `ToSocketAddrs`, `Arc`, `Mutex`, `Duration`, and `crate::sys::unsupported`.

## Integration Points
This is selected by the platform networking module for `target_os = "uefi"` and provides the expected `TcpStream`, `TcpListener`, `UdpSocket`, `LookupHost`, and `lookup_host` names.

## Risks
The exposed API surface is broader than the implementation: many methods return `Unsupported`, and `fmt::Debug` for TCP types is still `todo!()`, so formatting these values panics. Timeout setters only update local state; enforcement is in TCP4 operations. IPv6 and all UDP/DNS functionality are absent.

## Test/Build Signals
Build signals are UEFI target compilation and absence of missing symbol errors for the shared `std::net` interface. Runtime validation would need firmware-backed TCP4 connect, bind, accept, read, write, and timeout tests.
