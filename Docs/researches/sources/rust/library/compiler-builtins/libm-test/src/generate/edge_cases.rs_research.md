# Research: sources/rust/library/compiler-builtins/libm-test/src/generate/edge_cases.rs

## Purpose

Generates concentrated inputs around numeric boundaries and mathematically interesting points. It targets the inputs most likely to expose libm defects: zeros, infinities, NaNs, subnormal boundaries, domain endpoints, asymptotes, exponent limits, and integer extrema.

## Important APIs/Data Structures

`EdgeCaseInput<Op>` is implemented for supported `RustArgs` tuple shapes. `float_edge_cases` builds deduplicated `Vec<F>` values by walking upward and downward in one-ULP steps. `int_edge_cases` builds values around integer min, max, zero, and operation-specific limits. `count_up`, `count_down`, and `int_count_around` perform the local neighborhood expansion. `get_test_cases<Op>` wraps the final iterator in `KnownSize`.

## Control Flow

For each argument position, the generator queries the operation domain, computes `check_point_count` and `check_near_count`, then collects standard constants and neighborhoods. Floating inputs include one, zero, negative one, signed zero, infinities, domain starts/ends, NaNs, custom NaN payloads, subnormal regions, and domain check points. Integer inputs include extrema and special ranges for `scalbn`/`ldexp` and shift operations. Tuple implementations combine per-argument iterators with Cartesian products.

## Dependencies

The file depends on listed framework types from `run_cfg.rs`, `op.rs`, and `num.rs`, plus `libm::support` traits. It also calls `crate::domain::get_domain` and `crate::generate::{KnownSize, product2, product3}`. Those dependencies define valid domains and size-checked Cartesian products, while this file owns the local selection strategy.

## Integration Points

Edge-case tests feed both Musl comparison and MPFR comparison suites. The generated iterator type is constrained through `Op: MathOp` and `Op::RustArgs: EdgeCaseInput<Op>`, so operation signatures determine which implementation is selected. `test_log` records per-argument edge counts for diagnosing unexpectedly large or small test sets.

## Risks

The generator can explode combinatorially for multi-argument functions because each argument's edge list is multiplied. Deduplication is bitwise for floats, which is intentional for signed zero and NaNs but can surprise callers expecting numeric equality. Domain metadata quality is critical; missing or overly broad domain points directly change coverage.

## Test/Build Signals

Build signals include trait implementation coverage for tuple signatures and `strict_mul` overflow checks in count computation. Runtime signals are log lines showing edge counts and failures from `CheckOutput` validation. Shift and exponent-limit handling should be watched when operation signatures or integer ranges change.
