# Research: sources/musl/src/network/res_msend.c

## Purpose
Implements parallel DNS message sending/retry logic over configured nameservers for musl resolver queries. The source is 325 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- `__res_msend_rc`: `int __res_msend_rc(int nqueries, const unsigned char *const *queries, const int *qlens, unsigned char *const *answers, int *alens, int asize, const struct resolvconf *conf)`.
- `__res_msend`: `int __res_msend(int nqueries, const unsigned char *const *queries, const int *qlens, unsigned char *const *answers, int *alens, int asize)`.
- Internal helpers: `cleanup`, `mtime`, `start_tcp`, `step_mh`.
- Data structures declared or shaped here: `pollfd`, `timespec`, `msghdr`, `(anonymous)`, `sockaddr_in6`, `sockaddr_in`, `resolvconf`.
- ABI/error constants referenced: `AF_INET`, `AF_INET6`.

## Control flow
- Control flow includes about 58 visible branch/loop constructs, 11 returns, and 4 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- Cancellation state or cancellation-aware syscalls are visible, making thread-cancellation boundaries part of the control-flow contract.
- A `switch` dispatch is present, so behavior depends on enumerated families/flags/opcodes rather than a single linear path.

## Dependencies
- Included headers: `<sys/socket.h>`, `<netinet/in.h>`, `<netinet/tcp.h>`, `<netdb.h>`, `<arpa/inet.h>`, `<stdint.h>`, `<string.h>`, `<poll.h>`, `<time.h>`, `<ctype.h>`, `<unistd.h>`, `<errno.h>`, `<pthread.h>`, `"stdio_impl.h"`, `"syscall.h"`, `"lookup.h"`.
- Observable helper/library calls: `__syscall`, `__res_msend`, `__get_resolv_conf`, `pthread_setcancelstate`, `memcpy`, `memset`, `close`, `sendto`, `connect`, `bind`, `poll`.
- Kernel syscalls referenced by name: `SYS_close`.
- I/O or kernel-facing calls present: `close`, `socket`, `connect`, `sendto`, `poll`.

## Integration points
- Calls other symbols in this listed subset such as `__get_resolv_conf` from `sources/musl/src/network/resolvconf.c`, `htons` from `sources/musl/src/network/htons.c`, `recvmsg` from `sources/musl/src/network/recvmsg.c`, `sendmsg` from `sources/musl/src/network/sendmsg.c`, `sendto` from `sources/musl/src/network/sendto.c`, `setsockopt` from `sources/musl/src/network/setsockopt.c`, `socket` from `sources/musl/src/network/socket.c`.
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.
- Syscall ABI changes, time64 fallbacks, or architecture register conventions can silently break compatibility if prototypes and argument widening are changed.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/res_msend.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`AF_INET`, `AF_INET6`) through success and failure cases.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
