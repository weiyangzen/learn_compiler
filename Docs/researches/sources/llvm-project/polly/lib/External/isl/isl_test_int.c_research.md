# Research: sources/llvm-project/polly/lib/External/isl/isl_test_int.c

## Purpose
This file is a low-level regression test for the `isl_int` abstraction. It checks arithmetic, division, comparison, gcd/lcm, divisibility, and optional small-integer optimization behavior across boundary-size values.

## Important APIs/Data Structures
The tests use `isl_int_init`, `isl_int_read`, arithmetic operations (`add`, `sub`, `mul`, `neg`, `abs`), exact and rounded division APIs, remainder, `gcd`, `lcm`, comparison helpers, and conversion/fits helpers. Test case arrays `int_unary_tests`, `int_binary_tests`, and optional `int_single_value_tests` describe expected inputs.

## Control Flow
`main` runs optional single-value representation tests, then iterates unary and binary tables. Helper invokers initialize integers from strings and, when `USE_SMALL_INT_OPT` is enabled, run each operation under all promoted/demoted representation combinations.

## Dependencies
It includes `isl_int.h`, `assert.h`, and `stdio.h`. When small integer optimization is active, it depends on internal `isl_sioimath_try_demote`, `isl_sioimath_promote`, and hash consistency.

## Integration Points
This is a backend conformance test for isl’s integer layer. Higher-level set/map algorithms rely on these exact arithmetic and comparison semantics.

## Risks
The test tables are extensive but finite. They emphasize boundary values around 32-bit, 64-bit, and unsigned-64 limits, but cannot prove all rounding and overflow paths. Representation-specific checks are compiled only under `USE_SMALL_INT_OPT`.

## Test/Build Signals
Success is silent with exit code zero. Any arithmetic mismatch triggers `assert`, often pinpointing the operation helper that failed.
