# Research: sources/rust/src/tools/miri/src/shims/unix/socket_address.rs

## Purpose

This file translates between target-memory Unix socket address structures and Rust `std::net::SocketAddr` values. It also implements a restricted `getaddrinfo`/`freeaddrinfo` model for TCP address resolution.

## Important APIs and Data Structures

- `EvalContextExt::getaddrinfo` resolves a UTF-8 node plus optional numeric service into a linked list of target `addrinfo` structures.
- `freeaddrinfo` recursively frees the linked list allocated by `getaddrinfo`.
- `read_socket_address` reads target `sockaddr`, `sockaddr_in`, or `sockaddr_in6` memory and returns `SocketAddr`.
- `write_socket_address` writes a `SocketAddr` to caller-provided target memory, truncating to the provided buffer length and writing back the full address length.
- Private `allocate_address_infos` and `free_address_infos` own allocation/deallocation of `addrinfo` nodes and `ai_addr` storage.

## Control Flow

`getaddrinfo` requires a non-null node, parses a numeric service if present, reads the node as UTF-8, and requires non-null hints with `ai_family == 0`, `ai_socktype == SOCK_STREAM`, `ai_protocol == 0`, and `ai_flags == 0`. It uses Rust's `ToSocketAddrs`; resolution failure emits a non-halting diagnostic, sets `EPROTO`, and returns `EAI_SYSTEM`. Successful results are converted into target `addrinfo` linked-list allocations.

`read_socket_address` first reads the generic `sockaddr` family field, then requires an exact IPv4 or IPv6 sockaddr length. It reads ports and IP bytes in network byte order while preserving IPv6 flowinfo and scope id in native order. `write_socket_address` builds a zeroed temporary `sockaddr_in` or `sockaddr_in6`, writes family/port/address fields, copies as much as fits into the caller buffer, frees the temporary, and stores the non-truncated size in `socklen_t`.

## Dependencies

The file depends on target libc layouts for `addrinfo`, `sockaddr`, `sockaddr_in`, `sockaddr_in6`, `sockaddr_storage`, `socklen_t`, and family constants. It uses Miri memory allocation, pointer dereference/projection, byte copying, C-string reading, diagnostics, and target environment detection for GNU `ai_flags` defaults.

## Integration Points

`socket.rs` calls `read_socket_address` for `bind` and `connect`, and `write_socket_address` for `accept4`, `getsockname`, and `getpeername`. Target foreign item routers call `getaddrinfo` and `freeaddrinfo`. Allocated address-info memory uses `MiriMemoryKind::SocketAddress` for the list nodes and machine memory for nested sockaddr storage.

## Risks

Resolution support is intentionally narrow: no null-node lookup, no nonnumeric service names, no family/protocol/flag hints, and only `SOCK_STREAM`. Address lengths must match exact target layouts on read, while writes may truncate silently like socket APIs expect. Endianness handling is manual for network-order fields. Recursive allocation/freeing must match memory kinds and list shape or leaks/double-frees can occur.

## Test and Build Signals

Build signals are successful Unix socket compilation with target libc layouts available. Runtime signals include `getaddrinfo` for numeric TCP services, `freeaddrinfo` leak-free cleanup, IPv4 and IPv6 bind/connect address decoding, address writeback for accept/name queries with both full and truncated buffers, correct null-pointer UB for required output pointers, and diagnostics for failed DNS/address resolution.
