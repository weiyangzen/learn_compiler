# Research: sources/musl/src/network/res_query.c

## Purpose
Provides the musl implementation of a compatibility wrapper that constructs and sends one DNS query in the musl network/libresolv/socket surface. The source is 26 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- `res_query`: `int res_query(const char *name, int class, int type, unsigned char *dest, int len)`.
- `res_search`: `weak alias for res_query`.
- Important macros/constants: `_BSD_SOURCE`.
- ABI/error constants referenced: `HOST_NOT_FOUND`, `NO_DATA`, `TRY_AGAIN`.

## Control flow
- Control flow includes about 4 visible branch/loop constructs, 5 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.

## Dependencies
- Included headers: `<resolv.h>`, `<netdb.h>`.
- Observable helper/library calls: `__res_mkquery`.

## Integration points
- Calls other symbols in this listed subset such as `__res_mkquery` from `sources/musl/src/network/res_mkquery.c`, `__res_send` from `sources/musl/src/network/res_send.c`.
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/res_query.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`HOST_NOT_FOUND`, `NO_DATA`, `TRY_AGAIN`) through success and failure cases.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
- Linkage signal: weak aliases in this file should be checked with symbol-table inspection as well as functional calls through both names.
