# Research: sources/musl/src/network/gethostbyname2.c

## Purpose
Provides a legacy `hostent` lookup entry point, bridging older resolver APIs onto musl hostname/address lookup helpers while preserving `h_errno` style reporting. The source is 25 lines and belongs to the `network` portion of the requested subset.

## Important APIs/data structures
- No separately parsed public function definition was detected; behavior is provided through declarations, constants, aliases, or compact wrapper code in this file.
- Data structures declared or shaped here: `hostent`.
- Important macros/constants: `_GNU_SOURCE`.
- ABI/error constants referenced: `NO_RECOVERY`.

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- Included headers: `<sys/socket.h>`, `<netdb.h>`, `<errno.h>`, `<stdlib.h>`.
- Observable helper/library calls: `malloc`, `free`, `gethostbyname2_r`.
- Memory-management calls present: `malloc`, `free`.

## Integration points
- Calls other symbols in this listed subset such as `gethostbyname2_r` from `sources/musl/src/network/gethostbyname2_r.c`.
- Integrates with libc networking callers through POSIX/BSD socket, resolver, interface, or service-database entry points; externally visible behavior is usually checked by network conformance tests and applications using `<netdb.h>`, `<arpa/inet.h>`, or socket APIs.

## Risks
- Networking behavior depends on kernel socket ABI, DNS/NSS-compatible parsing, byte-order exactness, and POSIX/GNU resolver edge cases.
- Allocation and cleanup paths must be audited for leaks, double frees, and correct partial-result cleanup on early errors.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/network/gethostbyname2.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`NO_RECOVERY`) through success and failure cases.
- Runtime signal: resolver/socket tests should include numeric and named inputs, invalid families/flags, error propagation, and kernel or DNS failure simulation where applicable.
