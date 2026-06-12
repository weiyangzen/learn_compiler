# Research: sources/musl/src/network/gethostbyaddr_r.c

## Purpose
Provides a legacy `hostent` lookup entry point, bridging older resolver APIs onto musl hostname/address lookup helpers while preserving `h_errno` style reporting. The source is 72 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- `gethostbyaddr_r`: `int gethostbyaddr_r(const void *a, socklen_t l, int af, struct hostent *h, char *buf, size_t buflen, struct hostent **res, int *err)`.
- Data structures declared or shaped here: `hostent`, `(anonymous)`, `sockaddr_in`, `sockaddr_in6`.
- Important macros/constants: `_GNU_SOURCE`.
- ABI/error constants referenced: `AF_INET`, `AF_INET6`, `EAI_AGAIN`, `EAI_FAIL`, `EAI_OVERFLOW`, `EAI_SYSTEM`, `NO_RECOVERY`, `TRY_AGAIN`.

## Control flow
- Control flow includes about 5 visible branch/loop constructs, 7 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- A `switch` dispatch is present, so behavior depends on enumerated families/flags/opcodes rather than a single linear path.

## Dependencies
- Included headers: `<sys/socket.h>`, `<netdb.h>`, `<string.h>`, `<netinet/in.h>`, `<errno.h>`, `<inttypes.h>`.
- Observable helper/library calls: `memcpy`, `getnameinfo`, `gethostbyaddr_r`.

## Integration points
- Calls other symbols in this listed subset such as `getnameinfo` from `sources/musl/src/network/getnameinfo.c`.
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/gethostbyaddr_r.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`AF_INET`, `AF_INET6`, `EAI_AGAIN`, `EAI_FAIL`, `EAI_OVERFLOW`, `EAI_SYSTEM`, `NO_RECOVERY`, `TRY_AGAIN`) through success and failure cases.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
