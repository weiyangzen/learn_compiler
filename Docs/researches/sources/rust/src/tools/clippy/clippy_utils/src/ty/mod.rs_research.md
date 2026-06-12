# Research: sources/rust/src/tools/clippy/clippy_utils/src/ty/mod.rs

## Purpose
This module is Clippy's broad utility layer over `rustc_middle::ty`. It helps lints lower HIR types, test traits and type properties, recover function signatures, inspect ADTs and enum discriminants, estimate layouts, build associated type projections, detect interior mutability, and reason about deref/field/Option/slice-like behavior.

## Important APIs/Data Structures
- Basic type helpers: `ty_from_hir_ty`, `is_copy`, `has_debug_impl`, `can_partially_move_ty`, `contains_adt_constructor`, `contains_ty_adt_constructor_opaque`, `get_iterator_item_ty`, `should_call_clone_as_function`, and `has_iter_method`.
- Trait queries: `implements_trait`, `implements_trait_with_env`, and `implements_trait_with_env_from_iter`.
- Type classification: `has_drop`, `is_must_use_ty`, `is_non_aggregate_primitive_type`, `is_recursively_primitive_type`, `is_isize_or_usize`, `needs_ordered_drop`, `is_unsafe_fn`, `is_uninit_value_valid_for_ty`, and `is_never_like`.
- Reference and equality helpers: `peel_and_count_ty_refs`, `peel_n_ty_refs`, and `same_type_modulo_regions`.
- Function-like signatures: `ExprFnSig`, `expr_sig`, `ty_sig`, `sig_from_bounds`, and `sig_for_projection`.
- ADT/layout helpers: `EnumValue`, `read_explicit_enum_value`, `get_discriminant_value`, `is_c_void`, `AdtVariantInfo`, `adt_and_variant_of_res`, and `approx_ty_size`.
- Projection/normalization helpers: `make_projection`, `make_normalized_projection`, `make_normalized_projection_with_regions`, and `normalize_with_regions`.
- `InteriorMut<'tcx>` caches recursive interior-mutability chains and supports configured ignore paths.
- Miscellaneous helpers: `deref_chain`, `get_adt_inherent_method`, field lookup functions, `option_arg_ty`, `has_non_owning_mutable_access`, `is_slice_like`, and `adjust_derefs_manually_drop`.

## Control Flow
Most helpers are thin, conservative wrappers around rustc queries. Trait checks erase/anonymize regions, create inference variables for missing generic args, build a `TraitRef`, and evaluate the obligation in the requested typing environment. Signature recovery first handles direct function/constructor paths, then unwraps boxed types, closures, function definitions, opaque bounds, function pointers, dynamic `Fn*` trait objects, projections, and type parameters.

Recursive checks use visited sets or caches to avoid loops. `contains_ty_adt_constructor_opaque` follows opaque self bounds while tracking seen opaque `DefId`s. `needs_ordered_drop` tracks seen types and treats selected allocation-only standard types specially. `InteriorMut` temporarily caches `None` to break recursive cycles, then stores the discovered chain of types ending in `UnsafeCell`. Projection helpers find associated type items by symbol, assert generic argument correctness in debug builds, and optionally normalize through rustc queries.

## Dependencies
This module depends on many rustc crates: HIR, type context, traits/evaluation, layout, MIR constants, ABI variant indexes, adjustments, regions, and normalization. It also imports `crate::paths`, `crate::res`, `crate::sym`, and the local `type_certainty` submodule.

## Integration Points
This is a central dependency for Clippy lints. The listed sibling files use it through `expr_type_is_certain` re-export and `expr_sig` in `sugg.rs`. Lints use these helpers to make decisions about copy/drop behavior, trait implementations, callable signatures, field access, interior mutability, and type-driven suggestion safety.

## Risks
The module wraps unstable compiler internals, so rustc API or semantic changes can invalidate assumptions. Trait evaluation asserts no inference variables and can return conservative false for escaping bound vars. Hardcoded diagnostic-name collections in `has_iter_method`, `needs_ordered_drop`, and `InteriorMut` can become stale. Approximate layout intentionally ignores some generic layout information. Projection helpers rely on "known valid" associated types and only avoid ICEs in release by returning `None`.

## Test/Build Signals
There is no local unit test module. Build failures catch many rustc API changes. Behavioral coverage is spread across Clippy UI tests for lints using type queries, trait checks, signature recovery, interior mutability, layout estimates, and projection normalization.
