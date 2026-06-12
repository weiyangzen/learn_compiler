# Research: sources/musl/src/network/getaddrinfo.c

## Purpose
Implements the POSIX `getaddrinfo` resolver and `freeaddrinfo`, combining host lookup, service lookup, address-family filtering, address sorting, and allocation of the returned `addrinfo` list. The source is 140 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- `getaddrinfo`: `int getaddrinfo(const char *restrict host, const char *restrict serv, const struct addrinfo *restrict hint, struct addrinfo **restrict res)`.
- Data structures declared or shaped here: `service`, `address`, `aibuf`.
- ABI/error constants referenced: `AF_INET`, `AF_INET6`, `AF_UNSPEC`, `AI_ADDRCONFIG`, `AI_ALL`, `AI_CANONNAME`, `AI_NUMERICHOST`, `AI_NUMERICSERV`, `AI_PASSIVE`, `AI_V4MAPPED`, `EAI_BADFLAGS`, `EAI_FAMILY`, `EAI_MEMORY`, `EAI_NODATA`, `EAI_NONAME`, `EAI_SYSTEM`.

## Control flow
- Control flow includes about 20 visible branch/loop constructs, 9 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- Cancellation state or cancellation-aware syscalls are visible, making thread-cancellation boundaries part of the control-flow contract.
- A `switch` dispatch is present, so behavior depends on enumerated families/flags/opcodes rather than a single linear path.

## Dependencies
- Included headers: `<stdlib.h>`, `<sys/socket.h>`, `<netinet/in.h>`, `<netdb.h>`, `<string.h>`, `<pthread.h>`, `<unistd.h>`, `<endian.h>`, `<errno.h>`, `"lookup.h"`.
- Observable helper/library calls: `__lookup_name`, `__lookup_serv`, `pthread_setcancelstate`, `calloc`, `memcpy`, `strlen`, `close`, `connect`, `getaddrinfo`.
- Memory-management calls present: `calloc`.
- I/O or kernel-facing calls present: `close`, `socket`, `connect`.

## Integration points
- Calls other symbols in this listed subset such as `__lookup_name` from `sources/musl/src/network/lookup_name.c`, `__lookup_serv` from `sources/musl/src/network/lookup_serv.c`, `htons` from `sources/musl/src/network/htons.c`, `socket` from `sources/musl/src/network/socket.c`.
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.
- Allocation and cleanup paths must be audited for leaks, double frees, and correct partial-result cleanup on early errors.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/getaddrinfo.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`AF_INET`, `AF_INET6`, `AF_UNSPEC`, `AI_ADDRCONFIG`, `AI_ALL`, `AI_CANONNAME`, `AI_NUMERICHOST`, `AI_NUMERICSERV`) through success and failure cases.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
