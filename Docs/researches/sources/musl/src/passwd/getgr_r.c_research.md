# Research: sources/musl/src/passwd/getgr_r.c

## Purpose
Implements group database lookup/parsing behavior for `struct group`, including membership lists and reentrant/static API variants as appropriate. The source is 49 lines and belongs to the `passwd` portion of the requested subset.

## Important APIs/data structures
- `getgrnam_r`: `int getgrnam_r(const char *name, struct group *gr, char *buf, size_t size, struct group **res)`.
- `getgrgid_r`: `int getgrgid_r(gid_t gid, struct group *gr, char *buf, size_t size, struct group **res)`.
- Internal helpers: `getgr_r`.
- Important macros/constants: `FIX`.

## Control flow
- Control flow includes about 4 visible branch/loop constructs, 3 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- Cancellation state or cancellation-aware syscalls are visible, making thread-cancellation boundaries part of the control-flow contract.

## Dependencies
- Included headers: `"pwf.h"`, `<pthread.h>`.
- Observable helper/library calls: `pthread_setcancelstate`, `free`, `memcpy`.
- Memory-management calls present: `free`.

## Integration points
- Calls other symbols in this listed subset such as `__getgr_a` from `sources/musl/src/passwd/getgr_a.c`.
- Integrates with libc account database APIs and callers expecting `/etc/passwd`, `/etc/group`, `/etc/shadow`, and optional nscd-compatible behavior.

## Risks
- Account database behavior depends on exact line parsing, reentrant buffer sizing, NSS/nscd fallback semantics, and preserving errno/reporting contracts.
- Allocation and cleanup paths must be audited for leaks, double frees, and correct partial-result cleanup on early errors.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/passwd/getgr_r.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: database tests should include valid lines, malformed lines, small caller buffers, missing records, and static-vs-reentrant API behavior.
