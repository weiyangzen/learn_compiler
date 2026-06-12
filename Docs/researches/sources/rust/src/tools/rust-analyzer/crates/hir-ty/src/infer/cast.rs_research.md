# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer/cast.rs

## Purpose

This file validates explicit Rust `as` casts after ordinary coercion has been attempted. It classifies source and target types into cast categories, emits inference diagnostics for invalid casts, and implements detailed pointer metadata rules for thin pointers, slices, trait objects, aliases, params, and function pointers. It complements coercion: a cast that is actually a valid coercion is accepted and recorded separately.

## Important APIs/Data Structures

- `Int` classifies integer-like cast types: signed/unspecified int, unsigned int, bool, char, C-like enum, and integer inference variable.
- `CastTy<'db>` classifies castable types as integer-like, float, function pointer, or raw pointer with pointee type and mutability.
- `CastTy::from_ty` maps a solver `Ty` into a cast category, including payload-free enums as C-like integer casts.
- `CastError` is the public diagnostic reason enum for invalid casts: bool/char targets, differing pointer kinds, sized-unsized casts, illegal casts, wide pointer/int issues, missing deref or intermediate pointer/int, nonscalar types, and auto-trait additions.
- `CastCheck<'db>` stores a deferred cast check and exposes `check`.
- `PointerKind<'db>` describes pointer metadata: thin, vtable, length, alias/param-derived metadata, or error.
- `pointer_kind` recursively determines metadata kind for pointee types, following struct and tuple tails.

## Control Flow

`CastCheck::check` structurally resolves the expression and cast target types, then first attempts ordinary coercion from source to target. If coercion succeeds, it records the source expression in `coercion_casts` and accepts the cast. It suppresses further errors for existing error types. It then rejects casts to known unsized targets with `CastToUnsized`, and finally delegates to `do_check`.

`do_check` classifies source and target with `CastTy::from_ty`. Function definitions can first coerce to function pointers. References get special handling: reference-to-number casts suggest deref or pointer paths, and reference-to-raw-pointer casts support the historical array-reference-to-element-pointer case through `check_ref_cast`. Non-classifiable cases become `NonScalar`.

Once both sides are classified, a match enforces Rust cast rules. Casts to bool, char except `u8 as char`, C-like enum targets, and function pointer targets are rejected as needed. Primitive numeric casts are allowed. Pointer-to-pointer casts go through `check_ptr_ptr_cast`, pointer-to-int through `check_ptr_addr_cast`, int-to-pointer through `check_addr_ptr_cast`, and function-pointer-to-pointer through `check_fptr_ptr_cast`.

Pointer-to-pointer validation compares metadata kinds. Thin targets are broadly allowed; thin-to-fat casts are rejected as sized-unsized casts. Trait object to trait object casts reconstruct principal/projection-only dynamic types to compare non-auto components and then ensure the destination does not add auto traits beyond the source plus auto supertraits. Other fat-to-fat casts require matching metadata kind.

## Dependencies

This file depends on `hir_def` ADT and trait signatures, `TraitFlags::AUTO`, `rustc_type_ir` type categories, `UintTy`, type visiting, type errors, and supertrait elaboration. It uses `InferenceContext` for coercion, sized checks, structural resolution, equality demands, lang items, and diagnostics. It relies on next-solver `Ty`, `TyKind`, `BoundExistentialPredicates`, `ExistentialPredicate`, `ParamTy`, `Region`, and `ObligationCause`.

## Integration Points

Expression inference creates `CastCheck` values and stores them in `InferenceContext::deferred_cast_checks`. `infer_finalize` runs them after fallback, so casts do not overconstrain numeric fallback. Accepted coercion-casts update `InferenceResult::coercion_casts`. Rejected casts emit `InferenceDiagnostic::InvalidCast` or `CastToUnsized`, later resolved through `InferenceContext::resolve_all`.

## Risks

Cast checking depends heavily on post-fallback structural resolution; running it earlier would change inference behavior. Several unknown pointer kind cases are accepted rather than diagnosed because the corresponding errors are commented out, which favors incomplete-code tolerance but can under-report. Function definition normalization is noted as a no-op in next-solver, so future solver behavior may require revisiting that path. Trait object auto-trait comparison must stay aligned with rustc's evolving pointer cast semantics. Recursive pointer metadata discovery through struct/tuple tails assumes unsizedness is only in the final field.

## Test/Build Signals

Relevant signals come from cast diagnostics and coercion tests: numeric casts, bool/char restrictions, fn item to fn pointer casts, reference-to-array raw pointer casts, raw pointer metadata casts, trait object auto-trait additions, int-to-wide-pointer failures, and casts involving inference variables. Build failures are likely if `TyKind`, dynamic predicate APIs, or solver coercion APIs change.
