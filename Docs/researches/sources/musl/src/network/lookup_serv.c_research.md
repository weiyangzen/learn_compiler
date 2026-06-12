# Research: sources/musl/src/network/lookup_serv.c

## Purpose
Implements service-name and numeric-port lookup for `getaddrinfo` and service database APIs. The source is 114 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- `__lookup_serv`: `int __lookup_serv(struct service buf[static MAXSERVS], const char *name, int proto, int socktype, int flags)`.
- ABI/error constants referenced: `AI_NUMERICSERV`, `EAI_NONAME`, `EAI_SERVICE`, `EAI_SYSTEM`.

## Control flow
- Control flow includes about 25 visible branch/loop constructs, 11 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- A `switch` dispatch is present, so behavior depends on enumerated families/flags/opcodes rather than a single linear path.

## Dependencies
- Included headers: `<sys/socket.h>`, `<netinet/in.h>`, `<netdb.h>`, `<ctype.h>`, `<string.h>`, `<stdlib.h>`, `<fcntl.h>`, `<errno.h>`, `"lookup.h"`, `"stdio_impl.h"`.
- Observable helper/library calls: `__lookup_serv`, `strlen`, `strncmp`, `strchr`, `fgets`.
- I/O or kernel-facing calls present: `fgets`.

## Integration points
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/lookup_serv.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`AI_NUMERICSERV`, `EAI_NONAME`, `EAI_SERVICE`, `EAI_SYSTEM`) through success and failure cases.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
