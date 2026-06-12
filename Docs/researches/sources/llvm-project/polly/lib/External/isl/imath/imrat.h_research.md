# Research: sources/llvm-project/polly/lib/External/isl/imath/imrat.h

## Purpose
`imrat.h` is the public C API for arbitrary-precision rational arithmetic. It defines rational storage, numerator/denominator accessors, rounding modes, and function prototypes implemented by `imrat.c`.

## Important APIs and Data Structures
`mpq_t` stores two `mpz_t` values, `num` and `den`. `MP_NUMER_P` and `MP_DENOM_P` return `mp_int` pointers into those fields. `mp_round_mode` defines `MP_ROUND_DOWN`, `MP_ROUND_HALF_UP`, `MP_ROUND_UP`, and `MP_ROUND_HALF_DOWN`. API groups cover lifecycle, reduction, getters, arithmetic, integer arithmetic, exponentiation, comparison, integer conversion, string output, decimal output, and parsing.

## Control Flow
The header only provides inline accessors. Behavioral flow is in `imrat.c`, with comments specifying canonical form, rounding behavior, and parsing formats.

## Dependencies
It includes `<stdbool.h>` and `imath.h`, and wraps declarations in `extern "C"` for C++ callers.

## Integration Points
`gmp_compat.h` includes this header for `mpq` wrappers, and `imdrover.c` includes it for rational tests. Public callers must use the lifecycle APIs before operating on `mpq_t`.

## Risks
Several parsing APIs are declared in comments beyond the portion shown in the implementation surface, so users must ensure implementation availability. Direct access through numerator/denominator references can break canonical form if callers mutate internals without reducing.

## Test and Build Signals
The header is indirectly tested by rational `.tc` execution and GMP compatibility test generation. Signature mismatches would surface in `imrat.c`, `gmp_compat.c`, and `imdrover.c` builds.
