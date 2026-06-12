# Research: sources/musl/src/passwd/putpwent.c

## Purpose
Serializes passwd/group/shadow database records to a stream using the libc public formatting contract. The source is 10 lines and belongs to the `passwd` portion of the requested subset.

## Important APIs/data structures
- `putpwent`: `int putpwent(const struct passwd *pw, FILE *f)`.
- Important macros/constants: `_GNU_SOURCE`.

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- Included headers: `<pwd.h>`, `<stdio.h>`.

## Integration points
- Integrates with libc account database APIs and callers expecting `/etc/passwd`, `/etc/group`, `/etc/shadow`, and optional nscd-compatible behavior.

## Risks
- Account database behavior depends on exact line parsing, reentrant buffer sizing, NSS/nscd fallback semantics, and preserving errno/reporting contracts.

## Test/build signals
- Build signal: compiling `sources/musl/src/passwd/putpwent.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: database tests should include valid lines, malformed lines, small caller buffers, missing records, and static-vs-reentrant API behavior.
