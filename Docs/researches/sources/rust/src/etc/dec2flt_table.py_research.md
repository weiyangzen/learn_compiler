# Research: sources/rust/src/etc/dec2flt_table.py

## Purpose

This Python script generates Rust source for precomputed powers-of-five tables used by decimal-to-floating-point conversion code. The generated table supports extended-precision scaling in the Eisel-Lemire algorithm by emitting normalized 128-bit significands as `(u64, u64)` pairs.

## Important APIs/Data Structures

- `HEADER` and `STATIC_WARNING` are Rust comments emitted at the top of generated output.
- `main()` computes exponent limits and prints Rust constants plus the `POWER_OF_FIVE_128` static.
- `minimum_exponent(base)` derives the lower exponent bound from the smallest subnormal `f64` and a 64-bit significand limit.
- `maximum_exponent(base)` derives the upper exponent bound from the maximum finite `f64`.
- `print_proper_powers(min_exp, max_exp, bias)` computes and prints the table. The `bias` parameter is calculated but not used in the current implementation.
- The generated Rust data structure is `pub(super) static POWER_OF_FIVE_128: [(u64, u64); N_POWERS_OF_FIVE]`.

## Control Flow

`main()` computes the minimum and maximum base-10 exponents and prints Rust constants for `SMALLEST_POWER_OF_FIVE`, `LARGEST_POWER_OF_FIVE`, and `N_POWERS_OF_FIVE`. It then calls `print_proper_powers`.

For negative exponents, `print_proper_powers` computes reciprocal powers by selecting a binary scale, dividing a power of two by `5^-q`, adding one for rounding conservatism, and truncating to fit 128 bits. A special branch handles exponents near zero differently from very negative exponents. For nonnegative exponents, it repeatedly shifts `5^q` until the most significant bit is in the 128-bit window, then truncates down to 128 bits. Each result is printed as high and low 64-bit hex words with a comment naming the power.

## Dependencies

- Python 3 is expected by the shebang, though the file keeps `from __future__ import print_function`.
- Standard library modules: `math` and `collections`.
- The generated output is Rust code consumed by decimal float conversion implementation elsewhere.
- Algorithmic lineage comes from Daniel Lemire's `fast_float` table generation script, as stated in the file header.

## Integration Points

- Run manually or by maintainers when regenerating decimal-to-float conversion tables.
- Emits Rust code to stdout; callers are expected to redirect it into the appropriate Rust source file.
- The generated constants define the exponent range expected by the conversion implementation.

## Risks

- Correctness depends on exact integer arithmetic and the exponent-bound formulas; small changes can cause subtle floating-point parsing bugs.
- The unused `bias` parameter suggests either leftover algorithm structure or an omitted use, which can confuse future maintainers.
- Generated output is not self-validating. Consumers need separate tests to catch off-by-one exponent ranges or rounding errors.
- `minimum_exponent` and `maximum_exponent` use floating logarithms to determine integer boundaries; boundary-sensitive changes should be independently checked.

## Test/Build Signals

- The immediate smoke test is running `python3 sources/rust/src/etc/dec2flt_table.py` and confirming it emits syntactically valid Rust.
- Meaningful validation comes from Rust parser/stdlib float conversion tests that exercise decimal strings around smallest, largest, midpoint, and boundary values.
- Diffing regenerated output against checked-in tables is a useful maintenance signal.
