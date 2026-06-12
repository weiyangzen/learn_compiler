# Research: sources/newlib-cygwin/newlib/libm/test/asin_vec.c

## Purpose

`asin_vec.c` provides the double-precision vector table for Newlib libm's `asin` test. It validates inverse sine across the valid domain `[-1, 1]`, domain-error cases outside that range, zero behavior, and several wider non-domain samples used to confirm invalid handling.

## Important APIs/Data Structures

- Includes `test.h`.
- Defines `one_line_type asin_vec[]`, containing 284 rows and a zero sentinel.
- Rows encode expected double results and one double input using high/low word pairs.
- Defines `test_asin(m)`, which invokes `run_vector_1(m, asin_vec, (char *)(asin), "asin", "dd")`.
- The `"dd"` signature identifies a double input and double return.

## Control Flow

There is no local algorithmic control flow. The test driver calls `test_asin(m)`, and `run_vector_1` iterates through `asin_vec`, calling `asin` and comparing each result.

The table starts with values below `-1.0`, which expect the invalid-domain result pattern. It then covers dense valid samples from just above `-1` through just below `1`, including near-zero and `f(0.00000) == 0`. Rows above `1.0`, as well as angle-like and large magnitude values outside `[-1, 1]`, switch back to the domain-error expectation.

## Dependencies

This file depends on:

- `test.h` and its `one_line_type`/`run_vector_1` definitions.
- The libm `asin` symbol.
- The shared vector representation for IEEE double values.
- The harness' interpretation of row exception fields, especially for invalid-domain rows.

## Integration Points

`test_asin` is the only exported test wrapper in the file. It fits the common libm-vector pattern used by the surrounding generated tests and is intended to be discovered or referenced by the broader libm test driver.

The table complements `asinf_vec.c` for float coverage and other inverse-trigonometric vector files with the same harness contract.

## Risks

- `asin` has sharp domain boundaries at `-1` and `1`; rows just outside the range intentionally expect failures, while rows near the boundary expect large finite outputs near `+/-pi/2`.
- Several rows carry tolerances below the common `64` value, so small differences in polynomial approximation or rounding can be visible.
- The table encodes expected values as raw words rather than decimal literals; manual edits can silently corrupt the intended bit pattern.
- Exception metadata for invalid inputs must remain aligned with the test harness' expectations.

## Test/Build Signals

Build success means this generated table compiles with the libm vector framework and links to `asin`. Runtime success means `test_asin` consumes all 284 rows, accepts valid-domain double results across `[-1, 1]`, and reports the expected invalid-domain behavior for inputs less than `-1` or greater than `1`.
