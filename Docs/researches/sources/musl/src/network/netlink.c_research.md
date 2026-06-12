# Research: sources/musl/src/network/netlink.c

## Purpose
Provides small netlink helpers for route/address/interface enumeration used by network interface APIs. The source is 52 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- `__rtnetlink_enumerate`: `int __rtnetlink_enumerate(int link_af, int addr_af, int (*cb)(void *ctx, struct nlmsghdr *h), void *ctx)`.
- Internal helpers: `__netlink_enumerate`.
- Data structures declared or shaped here: `nlmsghdr`, `(anonymous)`, `rtgenmsg`.

## Control flow
- Control flow includes about 9 visible branch/loop constructs, 7 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.

## Dependencies
- Included headers: `<errno.h>`, `<string.h>`, `<syscall.h>`, `<sys/socket.h>`, `"netlink.h"`.
- Observable helper/library calls: `__syscall`, `memset`.
- Kernel syscalls referenced by name: `SYS_close`.
- I/O or kernel-facing calls present: `socket`.

## Integration points
- Calls other symbols in this listed subset such as `recv` from `sources/musl/src/network/recv.c`, `send` from `sources/musl/src/network/send.c`, `socket` from `sources/musl/src/network/socket.c`.
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.
- Syscall ABI changes, time64 fallbacks, or architecture register conventions can silently break compatibility if prototypes and argument widening are changed.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/netlink.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
