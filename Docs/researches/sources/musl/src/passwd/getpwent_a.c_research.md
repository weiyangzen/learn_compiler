# Research: sources/musl/src/passwd/getpwent_a.c

## Purpose
Implements passwd database lookup/parsing behavior for `struct passwd`, including file-backed and reentrant API variants as appropriate. The source is 54 lines and belongs to the `passwd` portion of the requested subset.

## Important APIs/data structures
- `__getpwent_a`: `int __getpwent_a(FILE *f, struct passwd *pw, char **line, size_t *size, struct passwd **res)`.
- Internal helpers: `atou`.

## Control flow
- Control flow includes about 10 visible branch/loop constructs, 2 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- Cancellation state or cancellation-aware syscalls are visible, making thread-cancellation boundaries part of the control-flow contract.

## Dependencies
- Included headers: `"pwf.h"`, `<pthread.h>`.
- Observable helper/library calls: `pthread_setcancelstate`, `free`, `strchr`, `getline`.
- Memory-management calls present: `free`.
- I/O or kernel-facing calls present: `getline`.

## Integration points
- Integrates with libc account database APIs and callers expecting `/etc/passwd`, `/etc/group`, `/etc/shadow`, and optional nscd-compatible behavior.

## Risks
- Account database behavior depends on exact line parsing, reentrant buffer sizing, NSS/nscd fallback semantics, and preserving errno/reporting contracts.
- Allocation and cleanup paths must be audited for leaks, double frees, and correct partial-result cleanup on early errors.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/passwd/getpwent_a.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: database tests should include valid lines, malformed lines, small caller buffers, missing records, and static-vs-reentrant API behavior.
