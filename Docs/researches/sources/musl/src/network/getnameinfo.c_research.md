# Research: sources/musl/src/network/getnameinfo.c

## Purpose
Implements `getnameinfo`, converting socket addresses into numeric or resolved host/service names, including reverse DNS query construction and `/etc/hosts` reverse lookup support. The source is 203 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- `getnameinfo`: `int getnameinfo(const struct sockaddr *restrict sa, socklen_t sl, char *restrict node, socklen_t nodelen, char *restrict serv, socklen_t servlen, int flags)`.
- Internal helpers: `mkptr4`, `mkptr6`, `reverse_hosts`, `reverse_services`, `dns_parse_callback`.
- Data structures declared or shaped here: `address`.
- Important macros/constants: `PTR_MAX`, `RR_PTR`.
- ABI/error constants referenced: `AF_INET`, `AF_INET6`, `AF_UNSPEC`, `EAI_FAMILY`, `EAI_NONAME`, `EAI_OVERFLOW`, `NI_DGRAM`, `NI_NAMEREQD`, `NI_NUMERICHOST`, `NI_NUMERICSCOPE`, `NI_NUMERICSERV`.

## Control flow
- Control flow includes about 44 visible branch/loop constructs, 12 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- A `switch` dispatch is present, so behavior depends on enumerated families/flags/opcodes rather than a single linear path.

## Dependencies
- Included headers: `<netdb.h>`, `<limits.h>`, `<string.h>`, `<stdio.h>`, `<stdlib.h>`, `<sys/socket.h>`, `<netinet/in.h>`, `<arpa/inet.h>`, `<net/if.h>`, `<ctype.h>`, `<resolv.h>`, `"lookup.h"`, `"stdio_impl.h"`.
- Observable helper/library calls: `__lookup_ipliteral`, `__dns_parse`, `__res_mkquery`, `memcpy`, `strcpy`, `strlen`, `strncmp`, `strchr`, `fgets`, `inet_ntop`, `getnameinfo`.
- I/O or kernel-facing calls present: `fgets`.

## Integration points
- Calls other symbols in this listed subset such as `__lookup_ipliteral` from `sources/musl/src/network/lookup_ipliteral.c`, `__res_mkquery` from `sources/musl/src/network/res_mkquery.c`, `__res_send` from `sources/musl/src/network/res_send.c`, `ntohs` from `sources/musl/src/network/ntohs.c`.
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/getnameinfo.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`AF_INET`, `AF_INET6`, `AF_UNSPEC`, `EAI_FAMILY`, `EAI_NONAME`, `EAI_OVERFLOW`, `NI_DGRAM`, `NI_NAMEREQD`) through success and failure cases.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
