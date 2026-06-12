# Research: sources/rust/library/portable-simd/crates/test_helpers/src/lib.rs

## Purpose
Central test support crate for portable-simd, providing default proptest strategies, elementwise vector/scalar comparison helpers, lane-expansion macros, and target-specific test runner behavior.

## Important APIs/Data Structures
Exports modules `array`, `wasm` on wasm32, `biteq`, `approxeq`, and `subnormals`. Defines trait `DefaultStrategy`, `make_runner`, `test_1`, `test_2`, `test_3`, elementwise helpers for unary, binary, ternary, mask, scalar-rhs, scalar-lhs, approximate, and subnormal-flush comparisons, plus macros `test_lanes_helper!`, `test_lanes!`, and `test_lanes_panic!`.

## Control Flow
Concrete tests call a helper with vector and scalar closures. The helper generates scalar arrays, filters them with `prop_assume!`, converts arrays into vectors, compares vector results with scalar lane-wise results, and asserts equality through bit or approximate wrappers. Lane macros expand one const-generic test into many concrete `#[test]` functions, with fewer cases under Miri.

## Dependencies
Depends on proptest, `array` strategies, bit/approx equality modules, subnormal flushing logic, wasm 128-bit strategies on wasm32, and nightly `f16` support.

## Integration Points
This is the shared testing backbone for `core_simd` and `std_float` tests in this subset. Changes here affect the shape, number, and strictness of generated SIMD property tests.

## Risks
Because it is a test oracle layer, mistakes can create broad false positives or false negatives. Lane selection balances coverage against compile/runtime cost; commented-out lane counts mean not every lane size is tested. Miri uses fewer cases, so target-specific issues may need native runs.

## Test/Build Signals
Passing downstream operation tests demonstrate these helpers compile and drive property tests correctly. Helper failures usually surface as generated test panics with proptest shrinking output.
