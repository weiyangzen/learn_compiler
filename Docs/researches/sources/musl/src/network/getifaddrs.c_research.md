# Research: sources/musl/src/network/getifaddrs.c

## Purpose
Implements `getifaddrs`/`freeifaddrs` using netlink route and address dumps to synthesize interface address records. The source is 216 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- `freeifaddrs`: `void freeifaddrs(struct ifaddrs *ifp)`.
- `getifaddrs`: `int getifaddrs(struct ifaddrs **ifap)`.
- Internal helpers: `copy_addr`, `gen_netmask`, `copy_lladdr`, `netlink_msg_to_ifaddr`.
- Data structures declared or shaped here: `sockaddr_ll_hack`, `sockany`, `sockaddr`, `sockaddr_in`, `sockaddr_in6`, `ifaddrs_storage`, `ifaddrs`, `ifaddrs_ctx`, `ifinfomsg`, `ifaddrmsg`, `rtattr`.
- Important macros/constants: `_GNU_SOURCE`, `IFADDRS_HASH_SIZE`.
- ABI/error constants referenced: `AF_INET`, `AF_INET6`, `AF_PACKET`, `AF_UNSPEC`.

## Control flow
- Control flow includes about 29 visible branch/loop constructs, 7 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- A `switch` dispatch is present, so behavior depends on enumerated families/flags/opcodes rather than a single linear path.

## Dependencies
- Included headers: `<errno.h>`, `<string.h>`, `<stdlib.h>`, `<unistd.h>`, `<ifaddrs.h>`, `<syscall.h>`, `<net/if.h>`, `<netinet/in.h>`, `"netlink.h"`.
- Observable helper/library calls: `calloc`, `free`, `memcpy`, `memset`.
- Memory-management calls present: `calloc`, `free`.

## Integration points
- Calls other symbols in this listed subset such as `__rtnetlink_enumerate` from `sources/musl/src/network/netlink.c`.
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.
- Allocation and cleanup paths must be audited for leaks, double frees, and correct partial-result cleanup on early errors.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/getifaddrs.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`AF_INET`, `AF_INET6`, `AF_PACKET`, `AF_UNSPEC`) through success and failure cases.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
