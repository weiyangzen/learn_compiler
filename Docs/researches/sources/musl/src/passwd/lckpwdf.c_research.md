# Research: sources/musl/src/passwd/lckpwdf.c

## Purpose
Implements `lckpwdf.c` as part of the musl passwd/group/shadow account database surface, with behavior inferred from its listed source only. The source is 11 lines and belongs to the `passwd` portion of the requested subset.

## Important APIs/data structures
- `lckpwdf`: `int lckpwdf()`.
- `ulckpwdf`: `int ulckpwdf()`.

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- Included headers: `<shadow.h>`.

## Integration points
- Integrates with libc account database APIs and callers expecting `/etc/passwd`, `/etc/group`, `/etc/shadow`, and optional nscd-compatible behavior.

## Risks
- Account database behavior depends on exact line parsing, reentrant buffer sizing, NSS/nscd fallback semantics, and preserving errno/reporting contracts.

## Test/build signals
- Build signal: compiling `sources/musl/src/passwd/lckpwdf.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: database tests should include valid lines, malformed lines, small caller buffers, missing records, and static-vs-reentrant API behavior.
