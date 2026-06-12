# Research: sources/llvm-project/polly/lib/External/isl/imath/gmp_compat.c

## Purpose
`gmp_compat.c` implements a partial GMP-compatible API surface on top of imath integers and rationals. It lets code generated for selected `mpz_*` and `mpq_*` operations call `impz_*` and `impq_*` wrappers without linking directly to GMP.

## Important APIs and Data Structures
The file implements the prototypes from `gmp_compat.h`, including direct wrappers (`impz_add`, `impz_mul`, `impq_mul`), composed operations (`impz_addmul`, `impz_divexact`, `impz_pow_ui`), GMP corner-case compatibility (`impz_gcd`, `impz_lcm`, `impz_get_ui`, `impz_get_si`), division rounding modes (`impz_cdiv_q`, `impz_fdiv_q`, `impz_fdiv_r`, `impz_tdiv_q`, `impz_fdiv_q_ui`), and byte import/export (`impz_import`, `impz_export`). The `CHECK` macro asserts success unless `CHECK_RESULT` is defined, and `HOST_ENDIAN` detects native byte order.

## Control Flow
Most wrappers translate GMP argument order to imath argument order and assert that the imath result is `MP_OK`. Operations not directly present in imath create temporary `mpz_t` values, call primitive arithmetic, then clear temporaries. GMP-style division first computes imath truncating division, then adjusts the quotient for ceiling or floor semantics and recomputes remainders when needed. Import/export walk bytes according to word order and endian parameters, constructing or extracting imath digit arrays.

## Dependencies
The implementation depends on `gmp_compat.h`, `imath.h`, `imrat.h`, standard C headers, and a platform-specific `ssize_t` typedef path for Windows versus POSIX. It does not include GMP; the compatibility layer is built from imath.

## Integration Points
The generated compatibility tests in `tests/gmp-compat-test` compare these wrappers against real GMP behavior. `gmp_compat.h` exposes the `GMPZAPI` and `GMPQAPI` name-mapping macros used by generated imath C tests.

## Risks
This is intentionally partial GMP compatibility: import/export assert `nails == 0` and limited endian/order values. Some wrappers assume exact divisibility or nonzero divisors based on caller discipline. `CHECK` can assert-abort instead of returning errors. `impq_set_str` parses numerator and denominator but does not canonicalize before returning. Large string and byte conversions allocate with `malloc` and return allocated buffers when the caller passes `NULL`, matching GMP style but requiring caller cleanup.

## Test and Build Signals
The strongest build signal is the gmp compatibility test Makefile, which builds generated GMP and imath shared objects and runs the same generated random test vectors through both. Compiling this file requires the imath and rational objects and headers.
