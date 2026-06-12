# Research: sources/musl/src/passwd/pwf.h

## Purpose
Implements `pwf.h` as part of the musl passwd/group/shadow account database surface, with behavior inferred from its listed source only. The source is 15 lines and belongs to the `passwd` portion of the requested subset.

## Important APIs/data structures
- Header-only contract: this file exposes declarations, constants, and structure layouts consumed by companion implementation files.

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- Included headers: `<pwd.h>`, `<grp.h>`, `<shadow.h>`, `<stdio.h>`, `<errno.h>`, `<stdint.h>`, `<stdlib.h>`, `<string.h>`, `<limits.h>`.

## Integration points
- Calls other symbols in this listed subset such as `__getgr_a` from `sources/musl/src/passwd/getgr_a.c`, `__getgrent_a` from `sources/musl/src/passwd/getgrent_a.c`, `__getpw_a` from `sources/musl/src/passwd/getpw_a.c`, `__getpwent_a` from `sources/musl/src/passwd/getpwent_a.c`, `__parsespent` from `sources/musl/src/passwd/getspnam_r.c`.
- Integrates with libc account database APIs and callers expecting `/etc/passwd`, `/etc/group`, `/etc/shadow`, and optional nscd-compatible behavior.

## Risks
- Account database behavior depends on exact line parsing, reentrant buffer sizing, NSS/nscd fallback semantics, and preserving errno/reporting contracts.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.

## Test/build signals
- Build signal: compiling `sources/musl/src/passwd/pwf.h` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: database tests should include valid lines, malformed lines, small caller buffers, missing records, and static-vs-reentrant API behavior.
