# Research: sources/musl/src/network/res_send.c

## Purpose
Provides the musl implementation of a compatibility wrapper around the internal DNS send machinery in the musl network/libresolv/socket surface. The source is 17 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- `__res_send`: `int __res_send(const unsigned char *msg, int msglen, unsigned char *answer, int anslen)`.
- `res_send`: `weak alias for __res_send`.

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- Included headers: `<resolv.h>`, `<string.h>`.
- Observable helper/library calls: `__res_msend`, `memcpy`.

## Integration points
- Calls other symbols in this listed subset such as `__res_msend` from `sources/musl/src/network/res_msend.c`.
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/res_send.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
- Linkage signal: weak aliases in this file should be checked with symbol-table inspection as well as functional calls through both names.
