# Research: sources/newlib-cygwin/newlib/libm/test/erf_vec.c

## Purpose

`erf_vec.c` supplies double-precision error-function test vectors for the newlib libm harness. It checks `erf` over negative values near `-1`, small and medium positive values, and large positive values where the result should saturate toward one.

## Important APIs/Data Structures

- `one_line_type erf_vec[]` stores tolerance/metadata, `__LINE__`, expected result words, and input words.
- Rows cover ordinary `erf` behavior as well as saturation-style cases near inputs from roughly `21.0` through `29.5`.
- `test_erf(m)` invokes `run_vector_1(m, erf_vec, (char *)(erf), "erf", "dd")`.
- The `"dd"` signature encodes a double-returning function with one double argument.

## Control Flow

The only executable path is the wrapper. The test driver calls `test_erf`, which delegates to `run_vector_1`. The runner reconstructs each input, calls `erf`, compares the result against the expected bits and tolerance, and stops at the trailing `0,` sentinel.

## Dependencies

The file depends on `test.h` for `one_line_type` and `run_vector_1`, and on the linked libm `erf` implementation. It relies on the harness correctly interpreting double word pairs and tolerance fields.

## Integration Points

`test_erf` is the libm suite entry point for this vector set. The data complements `erfc_vec.c` because `erfc(x)` is mathematically related to `1 - erf(x)`, giving the broader suite coverage for both direct and complementary error-function paths.

## Risks

Large positive inputs stress saturation and underflow behavior in supporting approximations. Negative inputs require correct odd-function behavior and sign handling. Bit-pattern expectations are sensitive to rounding policy and platform floating-point details. A wrong signature string or function-pointer cast would invalidate all comparisons.

## Test/Build Signals

Build signals include successful compilation and linking with `erf` and the vector runner. Runtime signals include passing comparisons for negative, near-zero, and saturation-region rows, plus useful line-number diagnostics for any mismatches.
