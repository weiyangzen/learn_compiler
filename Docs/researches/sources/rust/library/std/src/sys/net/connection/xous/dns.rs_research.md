# Research: sources/rust/library/std/src/sys/net/connection/xous/dns.rs

## Purpose
Implements Xous DNS lookup by sending a raw query buffer to the DNS server and iterating over returned encoded IP records.

## Important APIs/Data Structures
`LookupHostQuery([u8; 4096])` is the aligned IPC buffer. `LookupHost` stores the buffer, requested port, current offset, and count. `lookup_host` is the public constructor and `Iterator` yields `SocketAddr`.

## Control Flow
`lookup_host` copies the query string into the request buffer, lends it mutably to `dns_server()` with `DnsLendMut::RawLookup`, validates the first result byte, records the count byte, and sets offset to the first record. `next` reads a family marker byte, then decodes IPv4 or IPv6 bytes into socket addresses with the stored port.

## Dependencies
Depends on Xous `lend_mut`, `dns_server`, `DnsLendMut`, and Rust socket address types.

## Integration Points
Re-exported by `xous/mod.rs` as the Xous implementation of `lookup_host`, which is consumed by the shared `ToSocketAddrs` flow.

## Risks
IPC errors are unwrapped, so transport failure panics instead of returning `io::Error`. The `count` field is stored but not enforced during iteration. The IPv6 decode slice starts at `self.offset + 1`, which appears to skip one byte after the family marker. Long queries are silently truncated to 4096 bytes by the zip copy.

## Test/Build Signals
Build validates IPC enum names and socket address constructors. Runtime signals need DNS server responses for IPv4, IPv6, failure status, long query handling, and iterator termination.
