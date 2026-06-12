# Research: sources/rust/library/portable-simd/crates/core_simd/tests/mask_ops_impl/mask_macros.rs

## Purpose
Defines the reusable macro that generates boolean mask operator tests for concrete mask vector aliases and lane counts.

## Important APIs/Data Structures
The `mask_tests!` macro creates a module per mask alias, imports `core_simd::simd::$vector as Vector`, defines `LANES`, helper functions `from_slice`, `apply_unary_lanewise`, `apply_binary_lanewise`, scalar-lhs/rhs helpers, and fixed boolean arrays `A` and `B`. It generates tests for `BitAnd`, `BitAndAssign`, `BitOr`, `BitOrAssign`, `BitXor`, `BitXorAssign`, scalar boolean operands, scalar assignment forms, and `Not`.

## Control Flow
Each generated test builds concrete mask values from fixture slices, computes an expected value by applying scalar boolean logic lane-by-lane, then compares the mask operation result with the expected mask. Scalar tests use identities such as `a & true == a` and `a | false == a` plus explicit lane-wise xor expectations.

## Dependencies
Depends on concrete mask aliases exported by `core_simd::simd` and optionally `wasm_bindgen_test` attributes for wasm32 browser tests.

## Integration Points
Used by `mask8.rs`, `mask16.rs`, `mask32.rs`, `mask64.rs`, and `masksize.rs` to cover all selected mask element widths and lane counts from one definition.

## Risks
Coverage is fixture-based rather than property-based, so it validates representative bit patterns but not every possible mask. Macro mistakes affect every concrete mask module. Scalar operand impls are easy to miss during operator refactors and are explicitly protected here.

## Test/Build Signals
Generated tests pass when mask boolean operators and assignment operators match lane-wise boolean semantics for each instantiated vector alias.
