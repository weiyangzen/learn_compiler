# Research: sources/musl/src/prng/rand.c

## Purpose
Provides the musl implementation of a implements ISO C `rand`/`srand` with musl global state in the musl pseudo-random number generation surface. The source is 15 lines and belongs to the `prng` portion of the requested subset.

## Important APIs/data structures
- `srand`: `void srand(unsigned s)`.
- `rand`: `int rand(void)`.

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- Included headers: `<stdlib.h>`, `<stdint.h>`.

## Integration points
- Integrates with libc PRNG entry points and must preserve deterministic sequences for callers that seed and compare generated values.

## Risks
- PRNG behavior is ABI-visible because seeds, global state, and historical POSIX/BSD sequences must remain reproducible.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/prng/rand.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: deterministic sequence tests should seed known values and compare multiple generated outputs across public and internal entry points.
