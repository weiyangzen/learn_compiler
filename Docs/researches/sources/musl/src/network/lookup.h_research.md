# Research: sources/musl/src/network/lookup.h

## Purpose
Declares musl internal resolver data structures and helper APIs shared by `getaddrinfo`, legacy host lookup, service lookup, and resolver code. The source is 55 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- Header-only contract: this file exposes declarations, constants, and structure layouts consumed by companion implementation files.
- Data structures declared or shaped here: `aibuf`, `addrinfo`, `sa`, `sockaddr_in`, `sockaddr_in6`, `address`, `service`, `resolvconf`.
- Important macros/constants: `LOOKUP_H`, `MAXNS`, `MAXADDRS`, `MAXSERVS`.

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- Included headers: `<stdint.h>`, `<stddef.h>`, `<features.h>`, `<netinet/in.h>`, `<netdb.h>`.
- Observable helper/library calls: `__lookup_name`, `__lookup_serv`, `__lookup_ipliteral`, `__dns_parse`, `__get_resolv_conf`.

## Integration points
- Calls other symbols in this listed subset such as `__get_resolv_conf` from `sources/musl/src/network/resolvconf.c`, `__lookup_ipliteral` from `sources/musl/src/network/lookup_ipliteral.c`, `__lookup_name` from `sources/musl/src/network/lookup_name.c`, `__lookup_serv` from `sources/musl/src/network/lookup_serv.c`, `__res_msend_rc` from `sources/musl/src/network/res_msend.c`.
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/lookup.h` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
