# Research: sources/rust/library/std/src/sys/net/connection/sgx.rs

## Purpose
This file implements Fortanix SGX network connection support using enclave usercalls, with limited TCP support and unsupported UDP.

## Important APIs/Data Structures
Types are `Socket`, `TcpStream`, `TcpListener`, uninhabited `UdpSocket`, `NonIpSockAddr`, and uninhabited `LookupHost`. It uses `Arc<FileDesc>` plus optional local/peer address strings.

## Control Flow
SGX cannot do normal DNS resolution, so its `each_addr` tries `ToSocketAddrs` and also recovers host strings from a custom `NonIpSockAddr` error. `TcpStream::connect` calls `usercalls::connect_stream`; `TcpListener::bind` calls `bind_stream`; `accept` calls `accept_stream`. Read/write/vectored I/O delegate to `FileDesc`. Many socket options and timeouts return `sgx_ineffective` defaults, while zero durations still return `ZERO_TIMEOUT`. UDP methods are uninhabited/unsupported.

## Dependencies
It depends on `usercalls`, `FileDesc`, `Arc`, `sgx_ineffective`, `unsupported`, Rust networking types, and `Duration`.

## Integration Points
Selected for Fortanix SGX by `connection/mod.rs`. It backs `std::net` TCP APIs in enclaves and provides a custom `lookup_host_string` path for hostname preservation.

## Risks
The hostname recovery path is explicitly documented as a hack and can break custom `ToSocketAddrs` implementations. Timeouts and many options are ineffective, so API calls may report success/defaults without changing runtime behavior. UDP is completely unsupported. Socket extraction can fail when `Arc` has multiple references.

## Test/Build Signals
The local `unparseable_sockaddr` test validates the `NonIpSockAddr` hostname path. Fortanix SGX networking builds and TCP usercall tests are the main integration signals.
