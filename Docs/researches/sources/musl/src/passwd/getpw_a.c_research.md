# Research: sources/musl/src/passwd/getpw_a.c

## Purpose
Implements passwd database lookup/parsing behavior for `struct passwd`, including file-backed and reentrant API variants as appropriate. The source is 142 lines and belongs to the `passwd` portion of the requested subset.

## Important APIs/data structures
- `__getpw_a`: `int __getpw_a(const char *name, uid_t uid, struct passwd *pw, char **buf, size_t *size, struct passwd **res)`.

## Control flow
- Control flow includes about 17 visible branch/loop constructs, 2 returns, and 11 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- Cancellation state or cancellation-aware syscalls are visible, making thread-cancellation boundaries part of the control-flow contract.

## Dependencies
- Included headers: `<pthread.h>`, `<byteswap.h>`, `<string.h>`, `<unistd.h>`, `"pwf.h"`, `"nscd.h"`.
- Observable helper/library calls: `pthread_setcancelstate`, `realloc`, `strcmp`, `fopen`, `fclose`.
- Memory-management calls present: `realloc`.
- I/O or kernel-facing calls present: `fopen`, `fclose`.

## Integration points
- Calls other symbols in this listed subset such as `__getpwent_a` from `sources/musl/src/passwd/getpwent_a.c`.
- Integrates with libc account database APIs and callers expecting `/etc/passwd`, `/etc/group`, `/etc/shadow`, and optional nscd-compatible behavior.

## Risks
- Account database behavior depends on exact line parsing, reentrant buffer sizing, NSS/nscd fallback semantics, and preserving errno/reporting contracts.
- Allocation and cleanup paths must be audited for leaks, double frees, and correct partial-result cleanup on early errors.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/passwd/getpw_a.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: database tests should include valid lines, malformed lines, small caller buffers, missing records, and static-vs-reentrant API behavior.
