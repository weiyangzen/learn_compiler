# Research: sources/musl/src/prng/drand48.c

## Purpose
Provides the musl implementation of a implements `drand48` using global rand48 state in the musl pseudo-random number generation surface. The source is 17 lines and belongs to the `prng` portion of the requested subset.

## Important APIs/data structures
- `erand48`: `double erand48(unsigned short s[3])`.
- `drand48`: `double drand48(void)`.
- Data structures declared or shaped here: `(anonymous)`.

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- Included headers: `<stdlib.h>`, `<inttypes.h>`, `"rand48.h"`.

## Integration points
- Calls other symbols in this listed subset such as `__rand48_step` from `sources/musl/src/prng/__rand48_step.c`.
- Integrates with libc PRNG entry points and must preserve deterministic sequences for callers that seed and compare generated values.

## Risks
- PRNG behavior is ABI-visible because seeds, global state, and historical POSIX/BSD sequences must remain reproducible.

## Test/build signals
- Build signal: compiling `sources/musl/src/prng/drand48.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: deterministic sequence tests should seed known values and compare multiple generated outputs across public and internal entry points.
