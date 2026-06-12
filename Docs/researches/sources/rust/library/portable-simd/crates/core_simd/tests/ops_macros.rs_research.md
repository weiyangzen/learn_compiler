# Research: sources/rust/library/portable-simd/crates/core_simd/tests/ops_macros.rs

## Purpose
Provides the shared macro-generated property test suites for SIMD unary, binary, integer, signed integer, unsigned integer, and floating-point operations.

## Important APIs/Data Structures
Exports `impl_unary_op_test!`, `impl_binary_op_test!`, `impl_binary_checked_op_test!`, `impl_common_integer_tests!`, `impl_signed_tests!`, `impl_unsigned_tests!`, and `impl_float_tests!`. These macros call `test_helpers` elementwise comparison utilities, instantiate `Simd<Scalar, LANES>` aliases, and use `SimdInt`, `SimdUint`, `SimdFloat`, and comparison traits for method coverage.

## Control Flow
Concrete `*_ops.rs` files invoke one of the top-level macros. The macros emit modules and const-generic test bodies, then delegate lane expansion to `test_helpers::test_lanes!` or `test_lanes_panic!`. Property tests compare vector results with scalar closures, using precondition closures to avoid undefined or panicking scalar cases where needed.

## Dependencies
Depends on `core_simd::simd`, `test_helpers`, `proptest`, scalar operator traits from `core::ops`, and subnormal/bit-equality helpers for target-sensitive floating behavior.

## Integration Points
This file is the central test generator for nearly every scalar operation file in `core_simd/tests`. It defines what behavior the concrete signed, unsigned, and float operation test targets actually validate.

## Risks
A macro bug can create broad false confidence or widespread failures. Floating-point sections have target-specific accommodations for subnormals, signed zero, NaNs, and known QEMU/architecture issues. Integer division and remainder tests must carefully separate valid property inputs from explicit panic cases.

## Test/Build Signals
The macros themselves are validated indirectly when concrete op tests compile and run. Compile failures usually point to API signature drift; runtime failures identify a generated operation, lane count, and scalar type mismatch.
