# Research: sources/musl/src/network/gethostbyname_r.c

## Purpose
Provides a legacy `hostent` lookup entry point, bridging older resolver APIs onto musl hostname/address lookup helpers while preserving `h_errno` style reporting. The source is 11 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- `gethostbyname_r`: `int gethostbyname_r(const char *name, struct hostent *h, char *buf, size_t buflen, struct hostent **res, int *err)`.
- Data structures declared or shaped here: `hostent`.
- Important macros/constants: `_GNU_SOURCE`.
- ABI/error constants referenced: `AF_INET`.

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- Included headers: `<sys/socket.h>`, `<netdb.h>`.
- Observable helper/library calls: `gethostbyname2_r`.

## Integration points
- Calls other symbols in this listed subset such as `gethostbyname2_r` from `sources/musl/src/network/gethostbyname2_r.c`.
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/gethostbyname_r.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`AF_INET`) through success and failure cases.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
