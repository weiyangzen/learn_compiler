# Research: sources/musl/src/passwd/getspent.c

## Purpose
Implements shadow password database lookup/parsing behavior for `struct spwd`, including privileged file parsing and reentrant/static API variants as appropriate. The source is 14 lines and belongs to the `passwd` portion of the requested subset.

## Important APIs/data structures
- `setspent`: `void setspent()`.
- `endspent`: `void endspent()`.
- Data structures declared or shaped here: `spwd`.

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- Included headers: `"pwf.h"`.

## Integration points
- Integrates with libc account database APIs and callers expecting `/etc/passwd`, `/etc/group`, `/etc/shadow`, and optional nscd-compatible behavior.

## Risks
- Account database behavior depends on exact line parsing, reentrant buffer sizing, NSS/nscd fallback semantics, and preserving errno/reporting contracts.

## Test/build signals
- Build signal: compiling `sources/musl/src/passwd/getspent.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: database tests should include valid lines, malformed lines, small caller buffers, missing records, and static-vs-reentrant API behavior.
