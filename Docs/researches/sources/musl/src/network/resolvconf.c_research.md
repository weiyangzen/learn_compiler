# Research: sources/musl/src/network/resolvconf.c

## Purpose
Parses resolver configuration and hosts data needed by lookup code, including nameservers, search domains, ndots, attempts, and timeout values. The source is 94 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- `__get_resolv_conf`: `int __get_resolv_conf(struct resolvconf *conf, char *search, size_t search_sz)`.
- ABI/error constants referenced: `AF_UNSPEC`.

## Control flow
- Control flow includes about 23 visible branch/loop constructs, 2 returns, and 1 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- A `switch` dispatch is present, so behavior depends on enumerated families/flags/opcodes rather than a single linear path.

## Dependencies
- Included headers: `"lookup.h"`, `"stdio_impl.h"`, `<ctype.h>`, `<errno.h>`, `<string.h>`, `<stdlib.h>`, `<netinet/in.h>`.
- Observable helper/library calls: `__lookup_ipliteral`, `__get_resolv_conf`, `memcpy`, `strlen`, `strncmp`, `strchr`, `fgets`.
- I/O or kernel-facing calls present: `fgets`.

## Integration points
- Calls other symbols in this listed subset such as `__lookup_ipliteral` from `sources/musl/src/network/lookup_ipliteral.c`.
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/resolvconf.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`AF_UNSPEC`) through success and failure cases.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
