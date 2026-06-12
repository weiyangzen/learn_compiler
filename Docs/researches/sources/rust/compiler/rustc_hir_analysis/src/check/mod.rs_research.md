# Research: sources/rust/compiler/rustc_hir_analysis/src/check/mod.rs

## Purpose

`mod.rs` is the root of the `rustc_hir_analysis::check` phase. It declares submodules, installs query providers, implements shared signature and diagnostic helpers, checks destructor-related queries, validates wasm custom-section statics, and builds structured suggestions for missing trait items and associated item signatures.

## Important APIs and Data Structures

- Module declarations: `always_applicable`, `check`, `compare_eii`, `compare_impl_item`, `entry`, `intrinsic`, `region`, and `wfcheck`.
- Provider installer: `provide(providers)` registers `adt_destructor`, `adt_async_destructor`, `region_scope_tree`, `collect_return_position_impl_trait_in_trait_tys`, `compare_impl_item`, coroutine/region-dependent checks, and well-formedness queries.
- Destructor helpers: `adt_destructor` and `adt_async_destructor`.
- Diagnostics and suggestions: `missing_items_err`, `missing_items_must_implement_one_of_err`, `default_body_is_unstable`, `bounds_from_generic_predicates`, `fn_sig_suggestion`, and `suggestion_signature`.
- Layout and ABI helpers in this file include transparent-repr diagnostics, `potentially_plural_count`, and `check_function_signature`.

## Control Flow

During provider setup, this module overwrites relevant entries in the `Providers` table with check-phase query implementations. Destructor queries call calculation helpers and enforce async-drop constraints. Missing trait item diagnostics compute where to insert placeholder code, generate signatures from trait associated item metadata, preserve indentation, and attach labels for local trait items.

`check_function_signature` is the shared exact-signature comparator. It extracts local spans for argument/output mismatches, builds a non-body inference context, normalizes the actual function signature under an empty parameter environment, equates it with the expected signature, reports type errors with `PolySigs`, evaluates obligations, and resolves regions.

## Dependencies

The module depends on HIR visitors and nodes, type context queries, inference and trait-selection obligations, diagnostic builders, feature diagnostics, layout/ADT data, span utilities, and error types from `crate::errors`. It delegates substantial behavior to sibling modules, notably `compare_impl_item`, `region`, `wfcheck`, and `check`.

## Integration Points

This is the integration hub for the check phase. Other files use `check_function_signature` for entry-point and intrinsic validation, `potentially_plural_count` for diagnostics, and registered providers for queries used elsewhere in the compiler. It connects Drop and AsyncDrop impl validation with type queries, trait missing-item diagnostics with HIR suggestions, and wasm-specific `#[link_section]` validation with constant evaluation of static initializers.

## Risks

Provider registration is high leverage: a missed or wrong provider changes compiler query behavior globally. `check_function_signature` assumes an empty parameter environment and is appropriate for special signatures such as `main` and intrinsics, not arbitrary generic function checking. Suggestion generation re-sugars predicates and async return types from lowered representations, so it can become stale when HIR or associated item lowering changes. The wasm custom-section check evaluates static initializers and must avoid rejecting `.init_array` workarounds while still catching provenance-bearing data in custom sections.

## Test and Build Signals

Build signals include successful compilation of all check submodules and query provider wiring. Test signals include UI tests for missing trait items and suggestions, unstable default trait item bodies, destructor and async-drop behavior, transparent representation diagnostics, wasm custom-section statics, `main` and intrinsic signature checks through `check_function_signature`, and query behavior for region scope trees and impl-item comparison.
