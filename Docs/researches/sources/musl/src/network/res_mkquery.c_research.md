# Research: sources/musl/src/network/res_mkquery.c

## Purpose
Provides the musl implementation of a compatibility wrapper for constructing DNS query packets in the musl network/libresolv/socket surface. The source is 45 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- `__res_mkquery`: `int __res_mkquery(int op, const char *dname, int class, int type, const unsigned char *data, int datalen, const unsigned char *newrr, unsigned char *buf, int buflen)`.
- `res_mkquery`: `weak alias for __res_mkquery`.
- Data structures declared or shaped here: `timespec`.

## Control flow
- Control flow includes about 6 visible branch/loop constructs, 4 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.

## Dependencies
- Included headers: `<resolv.h>`, `<string.h>`, `<time.h>`.
- Observable helper/library calls: `__res_mkquery`, `memcpy`, `memset`.

## Integration points
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/res_mkquery.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
- Linkage signal: weak aliases in this file should be checked with symbol-table inspection as well as functional calls through both names.
