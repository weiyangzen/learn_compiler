# Research: sources/musl/src/passwd/putgrent.c

## Purpose
Serializes passwd/group/shadow database records to a stream using the libc public formatting contract. The source is 17 lines and belongs to the `passwd` portion of the requested subset.

## Important APIs/data structures
- `putgrent`: `int putgrent(const struct group *gr, FILE *f)`.
- Important macros/constants: `_GNU_SOURCE`.

## Control flow
- Control flow includes about 4 visible branch/loop constructs, 1 returns, and 2 `goto` edges, so error exits and cleanup paths are part of the core behavior.

## Dependencies
- Included headers: `<grp.h>`, `<stdio.h>`.

## Integration points
- Integrates with libc account database APIs and callers expecting `/etc/passwd`, `/etc/group`, `/etc/shadow`, and optional nscd-compatible behavior.

## Risks
- Account database behavior depends on exact line parsing, reentrant buffer sizing, NSS/nscd fallback semantics, and preserving errno/reporting contracts.

## Test/build signals
- Build signal: compiling `sources/musl/src/passwd/putgrent.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: database tests should include valid lines, malformed lines, small caller buffers, missing records, and static-vs-reentrant API behavior.
