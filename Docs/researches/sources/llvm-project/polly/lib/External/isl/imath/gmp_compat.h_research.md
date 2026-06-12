# Research: sources/llvm-project/polly/lib/External/isl/imath/gmp_compat.h

## Purpose
`gmp_compat.h` declares the imath-backed compatibility API for selected GMP `mpz_*` and `mpq_*` functions. It provides a stable include point for code that wants GMP-like names prefixed as `impz_` and `impq_`.

## Important APIs and Data Structures
The header includes `imath.h` and `imrat.h`, so its exported types are imath `mp_int` and `mp_rat`. `GMPZAPI(fun)` expands to `impz_fun`; `GMPQAPI(fun)` expands to `impq_fun`. Declared integer APIs cover initialization, clearing, arithmetic, comparisons, signed/unsigned scalar conversions, GCD/LCM, string conversion, division modes, import/export, and `sizeinbase`. Rational APIs cover initialization, clearing, comparison, multiplication, assignment, sign, numerator/denominator references, canonicalization, and string conversion.

## Control Flow
The header has no runtime control flow. Its main compile-time flow is name translation through macros and C++ compatibility through `extern "C"`.

## Dependencies
It depends on the imath integer and rational headers plus `<stddef.h>` for `size_t`. Implementations are in `gmp_compat.c`.

## Integration Points
Generated C test code includes this header for imath-side wrappers and creates GMP-like one-element array typedefs around `mpz_t` and `mpq_t`. External users can include this file to port a limited subset of GMP-using code to imath.

## Risks
The declarations can suggest broader GMP compatibility than the implementation actually provides. Several GMP behaviors are documented in comments as special or incomplete, especially import/export and corner cases. The macro names expose compatibility prefixes but do not create exact `mpz_*` aliases.

## Test and Build Signals
The header is exercised by `tests/gmp-compat-test/genctest.py` generated `imath_test.c`, and build correctness depends on all declared functions being implemented in `gmp_compat.c`.
