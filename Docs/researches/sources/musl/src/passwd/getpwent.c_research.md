# Research: sources/musl/src/passwd/getpwent.c

## Purpose
Implements passwd database lookup/parsing behavior for `struct passwd`, including file-backed and reentrant API variants as appropriate. The source is 37 lines and belongs to the `passwd` portion of the requested subset.

## Important APIs/data structures
- `setpwent`: `void setpwent()`.
- `endpwent`: `weak alias for setpwent`.
- Data structures declared or shaped here: `passwd`.

## Control flow
- Control flow includes about 3 visible branch/loop constructs, 4 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.

## Dependencies
- Included headers: `"pwf.h"`.
- Observable helper/library calls: `fopen`, `fclose`.
- I/O or kernel-facing calls present: `fopen`, `fclose`.

## Integration points
- Calls other symbols in this listed subset such as `__getpw_a` from `sources/musl/src/passwd/getpw_a.c`, `__getpwent_a` from `sources/musl/src/passwd/getpwent_a.c`.
- Integrates with libc account database APIs and callers expecting `/etc/passwd`, `/etc/group`, `/etc/shadow`, and optional nscd-compatible behavior.

## Risks
- Account database behavior depends on exact line parsing, reentrant buffer sizing, NSS/nscd fallback semantics, and preserving errno/reporting contracts.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/passwd/getpwent.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: database tests should include valid lines, malformed lines, small caller buffers, missing records, and static-vs-reentrant API behavior.
- Linkage signal: weak aliases in this file should be checked with symbol-table inspection as well as functional calls through both names.
