# Research: sources/rust/library/core/src/intrinsics/simd/mod.rs

## Purpose
This file declares compiler intrinsics for fixed-width `repr(simd)` vector types. It gives `core` and architecture-independent SIMD wrappers a common set of elementwise arithmetic, comparison, memory, reduction, conversion, selection, pointer, and floating-point operations.

## Important APIs/data structures
The API surface includes lane access (`simd_insert`, `simd_extract`, dynamic variants), vector construction (`simd_splat`), arithmetic and bitwise operations, funnel shifts and carry-less multiplication, numeric casts (`simd_cast`, `simd_as`), comparisons returning integer masks, `simd_shuffle`, gather/scatter and masked load/store operations, reductions, bitmask packing, vector selection, pointer provenance transformations, byte/bit operations, float rounding and math, and relaxed FMA. `SimdAlign` is a `ConstParamTy` enum that encodes masked load/store alignment requirements and must match rustc's internal representation.

## Control flow
Like the parent intrinsics module, most entries are compiler declarations with no Rust body. The control-flow contract is therefore in type parameters, const parameters, and safety documentation. Masked memory intrinsics branch conceptually per lane based on `0` or `!0` mask values; reductions specify ordered versus unordered accumulation; selection returns per-lane values from one of two vectors.

## Dependencies
The module imports `crate::marker::ConstParamTy` and exposes `pub mod scalable` for scalable vector tuple intrinsics. It depends on rustc support for `#[rustc_intrinsic]`, `#[rustc_nounwind]`, const intrinsic declarations, `repr(simd)` validation, mask representation, and backend lowering for vector instructions.

## Integration points
Higher-level portable SIMD and architecture-specific intrinsics depend on this file for backend-neutral operations. Codegen must lower these declarations into LLVM vector operations or target-specific instructions, while const-eval and Miri must implement supported const SIMD semantics. The scalable submodule integrates separate SVE-style tuple operations.

## Risks
Many APIs have strict preconditions: indices must be in bounds, shift counts below lane bit width, integer division operands valid, masks contain only `0` or `!0`, gather/scatter pointers readable or writable, and alignment matches `SimdAlign`. Float-to-integer unchecked casts are UB for NaN, infinity, or out-of-range values. Misrepresenting lane count, element type, or mask type can create backend miscompiles rather than local Rust errors.

## Test/build signals
Build signals include rustc intrinsic signature validation, SIMD type-checking errors, and feature-gate failures. Runtime and codegen confidence comes from portable SIMD tests, target intrinsic tests, Miri/const-eval coverage for const intrinsics, mask/gather/scatter UB tests, and backend assembly tests for common arithmetic and memory patterns.
