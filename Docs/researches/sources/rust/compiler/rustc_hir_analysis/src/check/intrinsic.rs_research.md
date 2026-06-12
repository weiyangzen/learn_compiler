# Research: sources/rust/compiler/rustc_hir_analysis/src/check/intrinsic.rs

## Purpose

`intrinsic.rs` type-checks compiler intrinsics exposed through `#[rustc_intrinsic]`. It validates each recognized intrinsic's generic parameter counts, safety, argument types, return type, ABI, and special lang-item-dependent shapes.

## Important APIs and Data Structures

- Main API: `check_intrinsic_type(tcx, intrinsic_id, span, intrinsic_name)`.
- Signature checker: `equate_intrinsic_type(tcx, span, def_id, n_tps, n_lts, n_cts, sig)`.
- Safety classifier: `intrinsic_operation_unsafety(tcx, intrinsic_id) -> hir::Safety`.
- The large `match intrinsic_name` maps symbols to `(type_params, const_params, inputs, output)`.
- Helper closures construct generic parameter types, bound-region `VaList` references, `TypeId`-related types, raw pointers, arrays, options, tuples, function pointers, SIMD/SVE signatures, atomics, and floating-point intrinsic signatures.

## Control Flow

The checker first reads the intrinsic's generics and creates a helper for type parameters. It builds common bound variables for anonymous regions and a closure environment region, determines the intrinsic safety from a curated safe-intrinsic list, and matches the intrinsic symbol to its expected generic counts and function signature components.

After the expected signature is assembled with Rust ABI and the computed safety, `equate_intrinsic_type` compares declared generic counts against expected lifetime/type/const counts. Only if the counts match does it call the shared `check_function_signature` helper with an `IntrinsicType` obligation cause. Unknown symbols emit `UnrecognizedIntrinsicFunction` and return early.

## Dependencies

The file depends on `rustc_span::sym` intrinsic symbols, HIR item/generic inspection, `TyCtxt` constructors for primitive and compound types, lang items such as `VaList`, `DynMetadata`, `Option`, `DiscriminantKind`, and type-id/type-struct items, and diagnostics from `crate::errors`. It reuses `check_function_signature` from the surrounding check module and relies on compiler-maintained intrinsic declarations in core and codegen to stay synchronized.

## Integration Points

The file sits between the core-library intrinsic declarations and compiler/codegen intrinsic handling. Its comment explicitly calls out the need to keep this list synchronized with `rustc_codegen_llvm` and `library/core/src/intrinsics.rs`. It also integrates with safety annotations on intrinsic declarations by comparing the declared safety against `intrinsic_operation_unsafety` and emitting a compiler diagnostic on mismatch.

## Risks

The central risk is drift: adding or changing an intrinsic requires matching symbol, signature, generic count, safety, core declaration, and backend implementation. Several signatures depend on lang items and target-sized constants, so missing lang items or wrong bound-region ordering can cause hard failures. The safe intrinsic allowlist is manually maintained and can become inconsistent with intrinsic declarations. The broad match covers many feature domains, including SIMD, SVE, atomics, variadics, contracts, type-id support, and GPU/offload intrinsics, so localized changes can affect unrelated compiler tests.

## Test and Build Signals

Signals include UI tests for wrong intrinsic generic counts, wrong declared types, unrecognized intrinsics, safety mismatches, variadic intrinsics, atomics, SIMD/SVE intrinsics, and lang-item-backed intrinsics. Build signals include successful compilation of core intrinsic declarations and backend intrinsic dispatch. A strong synchronization signal is that adding an intrinsic requires no errors from this checker, core declarations, or codegen intrinsic lowering.
