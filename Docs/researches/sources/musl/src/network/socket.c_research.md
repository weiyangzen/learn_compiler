# Research: sources/musl/src/network/socket.c

## Purpose
Provides the musl implementation of a thin syscall wrapper for `socket` in the musl network/libresolv/socket surface. The source is 21 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- `socket`: `int socket(int domain, int type, int protocol)`.

## Control flow
- Control flow includes about 4 visible branch/loop constructs, 2 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.

## Dependencies
- Included headers: `<sys/socket.h>`, `<fcntl.h>`, `<errno.h>`, `"syscall.h"`.
- Observable helper/library calls: `__syscall`.
- Kernel syscalls referenced by name: `SYS_fcntl`.
- I/O or kernel-facing calls present: `socket`.

## Integration points
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.
- Syscall ABI changes, time64 fallbacks, or architecture register conventions can silently break compatibility if prototypes and argument widening are changed.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/socket.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
