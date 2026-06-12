# Research: sources/rust-clippy/clippy_utils/src/ty/mod.rs

## Purpose
This is the central Clippy utility module for `rustc_middle::ty`. It provides trait checks, type-shape predicates, function-signature extraction, projection normalization, enum value reading, interior-mutability detection, field lookup, and iterator/collection-related helpers.

## Important APIs/data structures
Public functions include `ty_from_hir_ty`, `is_copy`, `has_debug_impl`, `implements_trait*`, `has_drop`, `is_must_use_ty`, `needs_ordered_drop`, reference peelers, `same_type_modulo_regions`, `expr_sig`, `ty_sig`, enum discriminant helpers, `approx_ty_size`, projection builders, `normalize_with_regions`, `deref_chain`, field lookup helpers, `option_arg_ty`, `has_non_owning_mutable_access`, and `is_slice_like`. Public types include `ExprFnSig`, `EnumValue`, `AdtVariantInfo`, and `InteriorMut`.

## Control flow
Small predicates often pattern-match `TyKind` directly or query rustc diagnostic/lang items. Trait implementation checks erase regions, build a `TraitRef`, and evaluate an obligation under a typing environment. Signature extraction first recognizes resolved function expressions, then falls back to closure, function pointer, dynamic `Fn*`, opaque, projection, or parameter-bound analysis. Projection helpers build `AliasTy` values and normalize them through rustc query APIs. `InteriorMut` recursively walks type structure with cycle and recursion-limit guards, caching the chain that reaches `UnsafeCell`.

## Dependencies
The module depends on a broad set of rustc type, trait-selection, MIR constant, layout, HIR, and ABI APIs. It imports `crate::paths` for configured path resolution, `crate::res` for resolution helpers, and `crate::sym` for diagnostic symbols. It re-exports `type_certainty::expr_type_is_certain`.

## Integration points
Lint code uses this file as a shared type-analysis toolbox. It connects HIR expressions to type signatures, checks trait and diagnostic-item relationships, reasons about drops and mutability, and normalizes associated types needed by iterator, deref, and callable-type lints.

## Risks
Many helpers assume post-typeck contexts and may return conservative `false`/`None` when inference variables, escaping bound vars, failed normalization, or unsupported polymorphic validity queries appear. Debug assertions in projection and generic-argument helpers catch known-contract violations. Recursive type walks must avoid cycles and recursion-limit overflows. Several helpers use hardcoded diagnostic symbols or collection lists that can lag library changes.

## Test/build signals
There is no local test module. The strongest signals are rustc API compilation, debug assertions during tests, and Clippy UI tests exercising lints that depend on trait checks, type normalization, suggestion signatures, drop analysis, and interior mutability.
