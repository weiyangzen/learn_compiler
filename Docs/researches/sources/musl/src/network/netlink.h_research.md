# Research: sources/musl/src/network/netlink.h

## Purpose
Defines netlink request structures, callback signatures, and helper prototypes shared by netlink-backed network files. The source is 94 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- Header-only contract: this file exposes declarations, constants, and structure layouts consumed by companion implementation files.
- Data structures declared or shaped here: `nlmsghdr`, `rtattr`, `rtgenmsg`, `ifinfomsg`, `ifaddrmsg`.
- Important macros/constants: `NETLINK_ROUTE`, `NLM_F_REQUEST`, `NLM_F_MULTI`, `NLM_F_ACK`, `NLM_F_ROOT`, `NLM_F_MATCH`, `NLM_F_ATOMIC`, `NLM_F_DUMP`, `NLMSG_NOOP`, `NLMSG_ERROR`, `NLMSG_DONE`, `NLMSG_OVERRUN`, ... .

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- Included headers: `<stdint.h>`.

## Integration points
- Calls other symbols in this listed subset such as `__rtnetlink_enumerate` from `sources/musl/src/network/netlink.c`.
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/netlink.h` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
