# Research: sources/musl/src/network/lookup_ipliteral.c

## Purpose
Parses numeric IPv4/IPv6 address literals into musl resolver address records, including IPv4-mapped behavior for IPv6 requests. The source is 55 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- `__lookup_ipliteral`: `int __lookup_ipliteral(struct address buf[static 1], const char *name, int family)`.
- Data structures declared or shaped here: `in_addr`, `in6_addr`.
- ABI/error constants referenced: `AF_INET`, `AF_INET6`, `EAI_NODATA`, `EAI_NONAME`.

## Control flow
- Control flow includes about 11 visible branch/loop constructs, 8 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.

## Dependencies
- Included headers: `<sys/socket.h>`, `<netinet/in.h>`, `<netdb.h>`, `<net/if.h>`, `<arpa/inet.h>`, `<limits.h>`, `<stdlib.h>`, `<string.h>`, `<ctype.h>`, `"lookup.h"`.
- Observable helper/library calls: `__lookup_ipliteral`, `memcpy`, `strchr`, `inet_pton`.

## Integration points
- Calls other symbols in this listed subset such as `__inet_aton` from `sources/musl/src/network/inet_aton.c`, `if_nametoindex` from `sources/musl/src/network/if_nametoindex.c`, `inet_pton` from `sources/musl/src/network/inet_pton.c`.
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/lookup_ipliteral.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`AF_INET`, `AF_INET6`, `EAI_NODATA`, `EAI_NONAME`) through success and failure cases.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
