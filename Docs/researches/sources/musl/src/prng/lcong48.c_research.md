# Research: sources/musl/src/prng/lcong48.c

## Purpose
Provides the musl implementation of a loads caller-provided rand48 state and multiplier/addend parameters in the musl pseudo-random number generation surface. The source is 8 lines and belongs to the `prng` portion of the requested subset.

## Important APIs/data structures
- `lcong48`: `void lcong48(unsigned short p[7])`.

## Control flow
- Control flow is intentionally small: validate/adapt arguments if needed, call the underlying helper or syscall, and return the result directly.

## Dependencies
- Included headers: `<stdlib.h>`, `<string.h>`, `"rand48.h"`.
- Observable helper/library calls: `memcpy`.

## Integration points
- Integrates with libc PRNG entry points and must preserve deterministic sequences for callers that seed and compare generated values.

## Risks
- PRNG behavior is ABI-visible because seeds, global state, and historical POSIX/BSD sequences must remain reproducible.

## Test/build signals
- Build signal: compiling `sources/musl/src/prng/lcong48.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Runtime signal: deterministic sequence tests should seed known values and compare multiple generated outputs across public and internal entry points.
