# Research: sources/rust/library/portable-simd/crates/core_simd/tests/autoderef.rs

## Purpose
Verifies that binary SIMD operator implementations accept owned vectors and references through Rust auto-deref/borrow combinations.

## Important APIs/Data Structures
Uses `core_simd::simd::f32x4`, `f32x4::splat`, and the `Add` implementation for `f32x4` with operands `x + y`, `x + &y`, `&x + y`, and `&x + &y`.

## Control Flow
The single `deref` test constructs two vectors, creates references to both, and asserts that every ownership/reference operand combination produces `f32x4::splat(3.0)`.

## Dependencies
Depends on portable SIMD and optionally `wasm_bindgen_test` for browser execution on wasm32.

## Integration Points
Exercises the operator forwarding/autoref layer generated for SIMD arithmetic rather than the arithmetic intrinsic itself. It protects ergonomic API use in downstream code where values may be borrowed.

## Risks
Operator impl refactoring can accidentally drop one reference combination even if owned arithmetic still works. The test uses only `f32x4` addition, so it is a representative smoke test rather than exhaustive coverage for every operator and lane type.

## Test/Build Signals
A pass confirms auto-deref operator coverage for the tested addition cases on native and wasm browser targets.
