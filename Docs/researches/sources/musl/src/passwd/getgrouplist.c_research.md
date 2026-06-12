# Research: sources/musl/src/passwd/getgrouplist.c

## Purpose
Implements group database lookup/parsing behavior for `struct group`, including membership lists and reentrant/static API variants as appropriate. The source is 81 lines and belongs to the `passwd` portion of the requested subset.

## Important APIs/data structures
- `getgrouplist`: `int getgrouplist(const char *user, gid_t gid, gid_t *groups, int *ngroups)`.
- Data structures declared or shaped here: `group`.
- Important macros/constants: `_GNU_SOURCE`.

## Control flow
- Control flow includes about 23 visible branch/loop constructs, 1 returns, and 5 `goto` edges, so error exits and cleanup paths are part of the core behavior.

## Dependencies
- Included headers: `"pwf.h"`, `<grp.h>`, `<string.h>`, `<limits.h>`, `<stdio.h>`, `<stdlib.h>`, `<byteswap.h>`, `<errno.h>`, `"nscd.h"`.
- Observable helper/library calls: `calloc`, `free`, `strcmp`, `fopen`, `fclose`.
- Memory-management calls present: `calloc`, `free`.
- I/O or kernel-facing calls present: `fopen`, `fclose`.

## Integration points
- Calls other symbols in this listed subset such as `__getgrent_a` from `sources/musl/src/passwd/getgrent_a.c`.
- Integrates with libc account database APIs and callers expecting `/etc/passwd`, `/etc/group`, `/etc/shadow`, and optional nscd-compatible behavior.

## Risks
- Account database behavior depends on exact line parsing, reentrant buffer sizing, NSS/nscd fallback semantics, and preserving errno/reporting contracts.
- Allocation and cleanup paths must be audited for leaks, double frees, and correct partial-result cleanup on early errors.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.

## Test/build signals
- Build signal: compiling `sources/musl/src/passwd/getgrouplist.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: database tests should include valid lines, malformed lines, small caller buffers, missing records, and static-vs-reentrant API behavior.
