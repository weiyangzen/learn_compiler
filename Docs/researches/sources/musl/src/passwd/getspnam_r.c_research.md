# Research: sources/musl/src/passwd/getspnam_r.c

## Purpose
Implements shadow password database lookup/parsing behavior for `struct spwd`, including privileged file parsing and reentrant/static API variants as appropriate. The source is 125 lines and belongs to the `passwd` portion of the requested subset.

## Important APIs/data structures
- `__parsespent`: `int __parsespent(char *s, struct spwd *sp)`.
- `getspnam_r`: `int getspnam_r(const char *name, struct spwd *sp, char *buf, size_t size, struct spwd **res)`.
- Internal helpers: `xatol`, `cleanup`.
- Data structures declared or shaped here: `stat`.

## Control flow
- Control flow includes about 23 visible branch/loop constructs, 20 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- Cancellation state or cancellation-aware syscalls are visible, making thread-cancellation boundaries part of the control-flow contract.

## Dependencies
- Included headers: `<fcntl.h>`, `<unistd.h>`, `<sys/stat.h>`, `<ctype.h>`, `<pthread.h>`, `"pwf.h"`.
- Observable helper/library calls: `pthread_setcancelstate`, `strlen`, `strncmp`, `strchr`, `snprintf`, `open`, `close`, `fopen`, `fclose`, `fgets`.
- I/O or kernel-facing calls present: `open`, `close`, `fopen`, `fclose`, `fgets`.

## Integration points
- Integrates with libc account database APIs and callers expecting `/etc/passwd`, `/etc/group`, `/etc/shadow`, and optional nscd-compatible behavior.

## Risks
- Account database behavior depends on exact line parsing, reentrant buffer sizing, NSS/nscd fallback semantics, and preserving errno/reporting contracts.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/passwd/getspnam_r.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: database tests should include valid lines, malformed lines, small caller buffers, missing records, and static-vs-reentrant API behavior.
