# Research: sources/musl/src/passwd/getspnam.c

## Purpose
Implements shadow password database lookup/parsing behavior for `struct spwd`, including privileged file parsing and reentrant/static API variants as appropriate. The source is 18 lines and belongs to the `passwd` portion of the requested subset.

## Important APIs/data structures
- No separately parsed public function definition was detected; behavior is provided through declarations, constants, aliases, or compact wrapper code in this file.
- Data structures declared or shaped here: `spwd`.
- Important macros/constants: `LINE_LIM`.

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- Included headers: `"pwf.h"`.
- Observable helper/library calls: `malloc`.
- Memory-management calls present: `malloc`.

## Integration points
- Calls other symbols in this listed subset such as `getspnam_r` from `sources/musl/src/passwd/getspnam_r.c`.
- Integrates with libc account database APIs and callers expecting `/etc/passwd`, `/etc/group`, `/etc/shadow`, and optional nscd-compatible behavior.

## Risks
- Account database behavior depends on exact line parsing, reentrant buffer sizing, NSS/nscd fallback semantics, and preserving errno/reporting contracts.
- Allocation and cleanup paths must be audited for leaks, double frees, and correct partial-result cleanup on early errors.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/passwd/getspnam.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: database tests should include valid lines, malformed lines, small caller buffers, missing records, and static-vs-reentrant API behavior.
