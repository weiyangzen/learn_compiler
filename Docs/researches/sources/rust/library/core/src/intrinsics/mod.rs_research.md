# Research: sources/rust/library/core/src/intrinsics/mod.rs

## Purpose
This file declares the unstable compiler intrinsic surface available to `core`. Most functions are not implemented in Rust here; they are compiler-known operations lowered by rustc, LLVM/codegen backends, const-eval, Miri, or fallback modules. It is the central contract between standard library wrappers and compiler implementation for atomics, pointer operations, volatile memory, numeric operations, type/layout queries, const-eval selection, varargs, contracts, and target/offload hooks.

## Important APIs/data structures
`AtomicOrdering` is a `ConstParamTy` enum whose discriminants must match rustc's internal atomic ordering constants. The file exposes atomic intrinsics, branch and optimizer hints (`assume`, `likely`, `unlikely`, `select_unpredictable`, `black_box`), memory and pointer primitives (`transmute`, `offset`, `copy_nonoverlapping`, `write_bytes`, volatile operations), arithmetic primitives (overflowing, unchecked, wrapping, saturating, bit operations), floating-point math intrinsics, metadata/layout functions (`size_of`, `align_of`, `offset_of`, `type_id`, `type_name`), panic/unwind hooks, const allocation helpers, contract checks, GPU/offload hooks, and C variadic helpers (`va_arg`, `va_copy`, `va_end`).

## Control flow
The dominant control flow is declarative: `#[rustc_intrinsic]` signatures provide names and type contracts to the compiler. A smaller set has Rust fallback bodies, such as prefetch no-ops, branch-likelihood wrappers around `cold_path`, `select_unpredictable` using `forget` for the unchosen value, pointer comparison returning conservative unknown values, contract checking stubs, and floating min/max helpers. Safety-sensitive functions generally encode preconditions in documentation rather than runtime checks.

## Dependencies
The file depends on `crate::ffi::{VaArgSafe, VaList}`, marker traits such as `Tuple`, `ConstParamTy`, `DiscriminantKind`, `PointeeSized`, and internal modules `bounds`, `fallback`, `gpu`, `mir`, and `simd`. It also relies on rustc attributes including `rustc_intrinsic`, `rustc_nounwind`, `rustc_intrinsic_const_stable_indirect`, `miri::intrinsic_fallback_is_spec`, const-stability attributes, and target/feature configuration.

## Integration points
Stable public APIs in `core::ptr`, `core::mem`, `core::hint`, primitive numeric methods, atomics, `core::any`, `core::panic`, and process abort facilities use these intrinsics through safer wrappers. Compiler components named in the module docs must stay synchronized with signatures and semantics, especially lowering in MIR, LLVM codegen, and const evaluation. The `simd` submodule extends this contract for vector operations.

## Risks
The primary risk is semantic drift between this file and compiler internals; enum discriminants, intrinsic names, constness, and safety preconditions are compiler ABI. Unsafe intrinsics can immediately create undefined behavior when wrappers pass invalid pointers, invalid layouts, unchecked arithmetic operands, non-inhabited or non-initializable types, or false optimizer assumptions. Const intrinsics are especially risky because stabilizing indirect const behavior can bake compiler-only capabilities into stable language behavior.

## Test/build signals
Build failures usually appear as compiler errors for unknown intrinsic names, mismatched intrinsic signatures, feature-gate/stability issues, or const-eval support gaps. Behavioral signals come from standard library tests for atomics, pointer and memory APIs, numeric primitive methods, Miri const-eval tests, compile-fail tests for UB preconditions, and backend/codegen tests that verify lowering to expected instructions.
