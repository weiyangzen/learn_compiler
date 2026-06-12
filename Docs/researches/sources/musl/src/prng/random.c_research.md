# Research: sources/musl/src/prng/random.c

## Purpose
Provides the musl implementation of a implements BSD/POSIX `random`/`srandom` compatibility aliases on musl PRNG state in the musl pseudo-random number generation surface. The source is 124 lines and belongs to the `prng` portion of the requested subset.

## Important APIs/data structures
- `srandom`: `void srandom(unsigned seed)`.
- `random`: `long random(void)`.
- Internal helpers: `lcg31`, `lcg64`, `loadstate`, `__srandom`.

## Control flow
- Control flow includes about 10 visible branch/loop constructs, 8 returns, and 1 `goto` edges, so error exits and cleanup paths are part of the core behavior.

## Dependencies
- Included headers: `<stdlib.h>`, `<stdint.h>`, `"lock.h"`, `"fork_impl.h"`.

## Integration points
- Integrates with libc PRNG entry points and must preserve deterministic sequences for callers that seed and compare generated values.

## Risks
- PRNG behavior is ABI-visible because seeds, global state, and historical POSIX/BSD sequences must remain reproducible.
- Static storage or global state can affect thread-safety/reentrancy expectations; reentrant variants must not expose stale shared buffers.

## Test/build signals
- Build signal: compiling `sources/musl/src/prng/random.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: deterministic sequence tests should seed known values and compare multiple generated outputs across public and internal entry points.
