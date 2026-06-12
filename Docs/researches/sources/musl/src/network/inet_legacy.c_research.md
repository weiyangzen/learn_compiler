# Research: sources/musl/src/network/inet_legacy.c

## Purpose
Implements an Internet address conversion helper, preserving legacy IPv4 syntax where required and integrating with `inet_pton`/`inet_ntop` style parsing or formatting. The source is 32 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- `inet_network`: `in_addr_t inet_network(const char *p)`.
- `inet_makeaddr`: `struct in_addr inet_makeaddr(in_addr_t n, in_addr_t h)`.
- `inet_lnaof`: `in_addr_t inet_lnaof(struct in_addr in)`.
- `inet_netof`: `in_addr_t inet_netof(struct in_addr in)`.
- Data structures declared or shaped here: `in_addr`.

## Control flow
- Control flow includes about 6 visible branch/loop constructs, 8 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.

## Dependencies
- Included headers: `<sys/socket.h>`, `<netinet/in.h>`, `<arpa/inet.h>`.

## Integration points
- Calls other symbols in this listed subset such as `inet_addr` from `sources/musl/src/network/inet_addr.c`, `ntohl` from `sources/musl/src/network/ntohl.c`.
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/inet_legacy.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
