# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/socket_inet.cc

## Purpose

`socket_inet.cc` implements Cygwin's Winsock-backed `fhandler_socket_wsock` base behavior and the `fhandler_socket_inet` IPv4/IPv6 socket handler. It translates POSIX socket operations onto Winsock while preserving Linux/POSIX edge semantics for nonblocking connect, address binding, shutdown, ancillary data, socket options, fork/exec inheritance, and signal-aware waits.

## Important APIs/Data Structures

- `fhandler_socket_wsock` owns the Windows socket handle, shared event slot, mutex/event handles, optional `WSAPROTOCOL_INFOW` duplication state, and common read/write/event/ioctl/fcntl behavior.
- `fhandler_socket_inet` adds INET-specific socket creation, bind/connect/listen/accept, name queries, message send/receive, and TCP/UDP option translations.
- Shared `wsa_event wsa_events[NUM_SOCKS]` and `socket_serial_number` track cross-process network event state for duplicated sockets.
- `search_wsa_event_slot()`, `init_events()`, `evaluate_events()`, and `wait_for_events()` are the central event-dispatch layer around `WSAEventSelect`, `WSAEnumNetworkEvents`, and `WSAWaitForMultipleEvents`.
- `get_inet_addr_inet()` normalizes AF_INET/AF_INET6 peer addresses and maps wildcard connect/send targets to loopback for Linux-like behavior.

## Control Flow

Socket creation validates type, calls Winsock `socket()`, and passes the result through `set_socket_handle()`, which configures handle inheritance, event notification, nonblocking mode, initial buffers, and possible `WSADuplicateSocket` fixup for non-inheritable/LSP sockets. `bind()` may set `SO_EXCLUSIVEADDRUSE` unless `SO_REUSEADDR` was observed, so stream binding matches POSIX expectations.

`connect()` converts addresses, handles AF_UNSPEC datagram disconnect, sets `connect_pending` before calling Winsock, and waits for `FD_CONNECT` when blocking. The event evaluator records connection errors, runs AF_LOCAL hook points from the shared base, preserves failed connect readiness, and converts Winsock errors such as `WSAEWOULDBLOCK`, `WSAEINVAL`, and `WSAEISCONN` into POSIX-facing results. `listen()` compensates for Winsock failure on unbound sockets by auto-binding to wildcard addresses, and `accept4()` allocates a Cygwin fd and initializes a new handler around the accepted socket.

Reads build `WSAMSG`/`WSABUF` arrays, wait for read or OOB events, optionally use `WSARecvMsg`, simulate `SO_OOBINLINE`, support `MSG_WAITALL` on streams, and split large buffers around 32-bit Winsock length fields. Writes funnel through `send_internal()`, split stream sends to `SO_SNDBUF`-sized chunks, support `WSASendMsg` when control data exists, raise `SIGPIPE` for stream shutdown unless `MSG_NOSIGNAL` is set, and implement UDP segmentation/coalescing control conversions around Windows-specific option formats.

## Dependencies

The file depends on Winsock2 extension APIs (`WSARecvMsg`, `WSASendMsg`, `WSADuplicateSocketW`, `WSAEventSelect`, `SIO_KEEPALIVE_VALS`), Cygwin fd allocation (`cygheap_fdnew`, `build_fh_dev`), shared NT objects (`NtCreateMutant`, `get_session_parent_dir`, `everyone_sd`), signal/cancellation waits, Cygwin errno conversion helpers, and capability probes in `wincap`.

## Integration Points

The handler plugs into Cygwin's `fhandler_socket` hierarchy and fd table, fork/exec fixup paths, `select`/`poll` readiness through shared Winsock events, POSIX `read`/`write`/`recv*`/`send*` syscalls, socket option syscalls, `fcntl(F_SETOWN/F_GETOWN)` SIGURG ownership, and standard-fd setup when accepted or created descriptors occupy fd 0-2.

## Risks

Correctness depends on shared event slot lifetime and mutex discipline across processes. Several behaviors are compensations for Winsock quirks: repeated `FD_CONNECT`, broken OOB inline mode, non-inheritable LSP sockets, one-byte boolean option results, and `recvfrom` failures after fork/connect races. Buffer splitting uses stack VLA-style arrays sized from user lengths, so very large iovec or length counts can stress stack usage. TCP keepalive and Fast Open behavior differs across Windows versions and relies on stored fallback state. `SO_REUSEADDR` and `SO_EXCLUSIVEADDRUSE` handling is intentionally non-Windows-native and can regress binding compatibility if changed casually.

## Test/Build Signals

Build coverage should include Winsock header compatibility, especially the local `u_long` and `cmsghdr` macro workarounds. Runtime signals include IPv4/IPv6 stream and datagram create/bind/connect/listen/accept, nonblocking connect with `poll`/`select`, wildcard-address connect/send mapping to loopback, shutdown before accept/connect, fork/exec/dup socket inheritance, OOB data with and without `SO_OOBINLINE`, `MSG_WAITALL`, large reads/writes over `UINT32_MAX` chunking, UDP_SEGMENT/UDP_GRO control messages, TCP keepalive options on old and new Windows capability sets, and `FIONBIO`/`FIONREAD`/`FIOASYNC` ioctl behavior.
