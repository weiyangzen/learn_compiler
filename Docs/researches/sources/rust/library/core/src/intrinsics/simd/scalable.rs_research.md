# Research: sources/rust/library/core/src/intrinsics/simd/scalable.rs

## Purpose
This file declares compiler intrinsics for scalable vector tuple operations, especially Arm SVE-style tuple create/get/set functionality. It covers types annotated with `#[rustc_scalable_vector]`, not ordinary fixed-width `repr(simd)` vectors.

## Important APIs/data structures
The file exposes `sve_tuple_create2`, `sve_tuple_create3`, and `sve_tuple_create4` to build scalable vector tuples, `sve_tuple_get` to extract a vector at const index `IDX`, and `sve_tuple_set` to replace one tuple component. The generic parameters separate tuple type `SVecTup` from element scalable vector type `SVec`.

## Control flow
There is no Rust implementation body. Each function is an unsafe, nounwind compiler intrinsic whose behavior is supplied by rustc/codegen. Conceptually, create functions assemble tuple lanes, `get` indexes one tuple element, and `set` produces a tuple with one element replaced.

## Dependencies
The file depends on compiler recognition of `#[rustc_intrinsic]`, `#[rustc_nounwind]`, scalable vector attributes, const generic tuple indices, and backend lowering to Clang-compatible SVE builtin behavior. It is imported by `intrinsics::simd::mod`.

## Integration points
Architecture-specific SIMD modules and any portable abstractions over SVE tuples use these declarations to avoid hand-encoding tuple representation. The names and signatures must line up with rustc's scalable-vector type checker and target backend support.

## Risks
The safety contract requires valid scalable vector tuple types and in-bounds `IDX` values. A mismatch between `SVecTup` and `SVec`, or an unsupported target/backend, can surface as compile errors or incorrect code generation. Because representation is compiler-defined, external code must not infer a stable ABI from these intrinsics.

## Test/build signals
Useful signals are target-specific SVE compile tests, codegen tests matching tuple create/get/set instructions, and type-checking tests for invalid tuple shapes or indices. Generic builds on non-SVE targets should still parse and gate these declarations correctly through compiler support.
