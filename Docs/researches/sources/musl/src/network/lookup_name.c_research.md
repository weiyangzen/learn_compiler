# Research: sources/musl/src/network/lookup_name.c

## Purpose
Implements the main internal hostname lookup engine, including hosts-file parsing, DNS query dispatch, search-domain handling, and address-family result filtering. The source is 437 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- `__lookup_name`: `int __lookup_name(struct address buf[static MAXADDRS], char canon[static 256], const char *name, int family, int flags)`.
- Internal helpers: `is_valid_hostname`, `name_from_null`, `name_from_numeric`, `name_from_hosts`, `dns_parse_callback`, `name_from_dns`, `name_from_dns_search`, `labelof`, `scopeof`, `prefixmatch`, `addrcmp`.
- Data structures declared or shaped here: `dpc_ctx`, `address`, `resolvconf`, `sockaddr_in6`, `sockaddr_in`.
- Important macros/constants: `RR_A`, `RR_CNAME`, `RR_AAAA`, `ABUF_SIZE`, `DAS_USABLE`, `DAS_MATCHINGSCOPE`, `DAS_MATCHINGLABEL`, `DAS_PREC_SHIFT`, `DAS_SCOPE_SHIFT`, `DAS_PREFIX_SHIFT`, `DAS_ORDER_SHIFT`.
- ABI/error constants referenced: `AF_INET`, `AF_INET6`, `AF_UNSPEC`, `AI_ALL`, `AI_NUMERICHOST`, `AI_PASSIVE`, `AI_V4MAPPED`, `EAI_AGAIN`, `EAI_FAIL`, `EAI_NODATA`, `EAI_NONAME`, `EAI_SYSTEM`.

## Control flow
- Control flow includes about 88 visible branch/loop constructs, 40 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- Cancellation state or cancellation-aware syscalls are visible, making thread-cancellation boundaries part of the control-flow contract.
- A `switch` dispatch is present, so behavior depends on enumerated families/flags/opcodes rather than a single linear path.

## Dependencies
- Included headers: `<sys/socket.h>`, `<netinet/in.h>`, `<netdb.h>`, `<net/if.h>`, `<arpa/inet.h>`, `<ctype.h>`, `<stdlib.h>`, `<string.h>`, `<fcntl.h>`, `<unistd.h>`, `<pthread.h>`, `<errno.h>`, `<resolv.h>`, `"lookup.h"`, `"stdio_impl.h"`, `"syscall.h"`.
- Observable helper/library calls: `__lookup_name`, `__lookup_ipliteral`, `__dns_parse`, `__res_mkquery`, `__get_resolv_conf`, `pthread_setcancelstate`, `memcpy`, `strcpy`, `strlen`, `strchr`, `close`, `fgets`, `connect`, `qsort`.
- I/O or kernel-facing calls present: `close`, `fgets`, `socket`, `connect`.

## Integration points
- Calls other symbols in this listed subset such as `__get_resolv_conf` from `sources/musl/src/network/resolvconf.c`, `__lookup_ipliteral` from `sources/musl/src/network/lookup_ipliteral.c`, `__res_mkquery` from `sources/musl/src/network/res_mkquery.c`, `__res_msend_rc` from `sources/musl/src/network/res_msend.c`, `getsockname` from `sources/musl/src/network/getsockname.c`, `socket` from `sources/musl/src/network/socket.c`.
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/lookup_name.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`AF_INET`, `AF_INET6`, `AF_UNSPEC`, `AI_ALL`, `AI_NUMERICHOST`, `AI_PASSIVE`, `AI_V4MAPPED`, `EAI_AGAIN`) through success and failure cases.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
