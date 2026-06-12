# Research: sources/newlib-cygwin/winsup/cygwin/net.cc

## Purpose

`net.cc` implements Cygwin's socket, resolver, interface, address-conversion, and byte-order compatibility layer. It wraps Cygwin socket file handlers for POSIX socket syscalls, translates Winsock and Windows name-service behavior into POSIX-like results, implements legacy host/service/protocol duplication helpers, provides interface enumeration over IP Helper APIs, and includes BIND-derived `inet_pton`/`inet_ntop` code.

## Important APIs and Data Structures

- Socket wrappers: `cygwin_socket`, `cygwin_sendto`, `cygwin_recvfrom`, `cygwin_setsockopt`, `cygwin_getsockopt`, `sockatmark`, `getpeereid`, `cygwin_connect`, `cygwin_accept`, `accept4`, `cygwin_bind`, `cygwin_getsockname`, `cygwin_listen`, `cygwin_shutdown`, `cygwin_getpeername`, `cygwin_recv`, `cygwin_send`, `cygwin_recvmsg`, `cygwin_sendmsg`, and `socketpair`.
- Resolver and database wrappers: `cygwin_gethostbyname`, `cygwin_gethostbyaddr`, `gethostbyname2`, `cygwin_getprotobyname`, `cygwin_getprotobynumber`, `cygwin_getservbyname`, `cygwin_getservbyport`, `cygwin_getaddrinfo`, `cygwin_freeaddrinfo`, `cygwin_getnameinfo`, and `cygwin_gai_strerror`.
- Address conversion: `cygwin_inet_ntoa`, `cygwin_inet_pton`, `cygwin_inet_ntop`, `inet_netof`, and `inet_makeaddr`.
- Interface APIs: `getifaddrs`, `freeifaddrs`, `get_ifconf`, `cygwin_if_nametoindex`, `cygwin_if_indextoname`, `if_nameindex`, and `if_freenameindex`.
- Error maps: `wsock_errmap`, `host_errmap`, and `gai_errmap`.
- Helper structures: `unionent`, `pservent`, `win64_servent`, `ifall`, and copied `addrinfo` chains built by `ga_dup`/`ga_duplist`.

## Control Flow

Most socket syscalls call the local `get(fd)` helper, which validates that the descriptor exists, is a socket, and is not `O_PATH`, then delegates to the corresponding `fhandler_socket` method. `cygwin_socket` chooses an AF_LOCAL/AF_UNIX or AF_INET/AF_INET6 device, strips `SOCK_NONBLOCK` and `SOCK_CLOEXEC`, creates a new fd, builds the socket handler, and installs it in the descriptor table. `accept4` and `socketpair` add extra POSIX compatibility behavior around handler-level operations.

Host/service/protocol database wrappers duplicate returned Winsock/libc structures into Cygwin-owned TLS buffers through `dup_ent`, avoiding caller exposure to Windows-owned static layouts and compensating for the 64-bit Windows `servent` field order. `gethostbyname2` initializes resolver state, handles numeric and RFC 6761 special names, then uses `res_search` and a guarded DNS-answer scan to build a `hostent` with aliases and addresses.

`cygwin_getaddrinfo` validates flags that Windows may ignore, manually enforces `AI_NUMERICSERV`, converts host/service names to wide strings, optionally performs IDN conversion, adjusts Windows hint defaults to approximate POSIX behavior, calls `GetAddrInfoW`, maps Winsock errors to EAI values, and deep-copies the result list. `cygwin_getnameinfo` performs the reverse wide-string call and locale conversion, including optional IDN decoding.

Interface enumeration calls `GetAdaptersAddresses`, counts unicast addresses, allocates an array of `ifall`, fills names, flags, addresses, netmasks, broadcast/destination fields, hardware metadata, MTU, metrics, and indexes. Disconnected interfaces without unicast addresses fall back to TCP/IP registry data for configured IPv4 addresses.

## Dependencies

This file depends on Winsock2, `mswsock`, IP Helper, resolver headers, Cygwin TLS buffers, descriptor tables, socket file handlers, path/runtime headers, and byte-order helpers from `asm/byteorder.h`. It calls Windows APIs including `GetNetworkParams`, `SetComputerNameExW`, `GetAdaptersAddresses`, `GetIpForwardTable`, `GetAddrInfoW`, `FreeAddrInfoW`, `GetNameInfoW`, `IdnToAscii`, and `IdnToUnicode`; and resolver APIs such as `res_init`, `res_search`, `dn_skipname`, `dn_expand`, and `dn_length1`.

## Integration Points

- `fhandler_socket` is the core implementation behind fd-based socket operations.
- `cygheap_fdget`, `cygheap_fdnew`, and `build_fh_dev` connect sockets to Cygwin descriptor management.
- TLS local buffers store `inet_ntoa`, `hostent`, `protoent`, `servent`, `mntent`, and interface-related temporary results.
- `netdb.cc` supplies sequential `getservent`/`getprotoent` style database iteration, while this file wraps lookup-style database calls.
- Resolver behavior depends on Cygwin's `_res` state and Windows network configuration.

## Risks

- POSIX and Winsock disagree on defaults, structure layout, error codes, IDN behavior, and service expansion; wrappers must keep compensating for those differences.
- DNS answer parsing in `gethostby_helper` mutates record fields in the answer buffer and depends on careful bounds checks to avoid corrupted packet issues.
- Interface enumeration has multiple fallback paths and mixes adapter API data with registry data, so disconnected or unusual adapters can expose incomplete metadata.
- TLS-owned duplicated structures can still surprise callers expecting reentrant behavior beyond the documented legacy API limits.
- Header compatibility workarounds around `u_long` and `cmsghdr` are sensitive to toolchain and win32api changes.

## Test and Build Signals

- Build signals include successful compilation against current win32api headers, resolver headers, `fhandler_socket` signatures, and `unionent` layout assumptions.
- Runtime tests should cover AF_INET, AF_INET6, AF_UNIX/AF_LOCAL creation, descriptor error handling, blocking and nonblocking send/receive, `accept4` flags, `socketpair`, `getaddrinfo`/`getnameinfo` flag combinations, IDN paths, numeric host/service paths, `gethostbyname2` for A/AAAA/CNAME data, interface enumeration, and byte-order exports.
- Error tests should verify Winsock-to-errno and Winsock-to-EAI mappings, `O_PATH` sockets, bad user pointers, invalid flags, and buffer overflow behavior in name conversion.
