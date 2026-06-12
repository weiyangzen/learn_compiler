# Research: sources/llvm-project/polly/lib/External/isl/isl_int_imath.h

## Purpose
`isl_int_imath.h` maps isl's integer abstraction onto IMath `mp_int` without the small-integer optimization. It allows isl to build without GMP while preserving the `isl_int_*` macro surface.

## Important APIs/Data Structures
- `typedef mp_int isl_int`.
- Lifetime uses `mp_int_alloc` and `mp_int_free`, so `isl_int` values are pointer-like IMath objects.
- Arithmetic and comparisons are mapped to `impz_*`, `mp_int_*`, and `isl_imath_*` helpers.
- Declares `uint32_t isl_imath_hash(mp_int v, uint32_t hash)` and maps `isl_int_hash` to it.
- `isl_int_free_str` is plain `free` for IMath string conversion.

## Control Flow
- Like the GMP header, this is macro adaptation. Users call `isl_int_*` operations and compile to IMath helper functions.
- Some operations use isl wrapper helpers where IMath does not exactly match the GMP-like API, for example `isl_imath_fits_slong_p`, `isl_imath_cdiv_q_ui`, `isl_imath_fdiv_q_ui`, and add/sub-multiply helpers.

## Dependencies
- Requires `<isl_imath.h>`, which provides IMath compatibility and isl-specific adapter functions.
- Assumes the broader includer provides standard declarations such as `free` when needed.

## Integration Points
- Selected by `isl_int.h` when `USE_IMATH_FOR_MP` is enabled and `USE_SMALL_INT_OPT` is disabled.
- Keeps parser, matrix, local-space, and LP code backend-neutral.

## Risks
- `isl_int_get_d` maps to `impz_get_si`, so it only provides signed-integer conversion rather than a full arbitrary precision floating conversion.
- Pointer-like `mp_int` lifetime differs from GMP's array-like `mpz_t`, increasing the importance of backend-specific initialization and clear paths.
- Semantic compatibility relies on the `isl_imath` adapter layer matching GMP conventions for division and normalization.

## Test/Build Signals
- IMath-only builds should compile without GMP symbols.
- Numeric tests should compare behavior with GMP for edge cases: negative division, exact division, large values, hash stability, and string parsing/printing.
