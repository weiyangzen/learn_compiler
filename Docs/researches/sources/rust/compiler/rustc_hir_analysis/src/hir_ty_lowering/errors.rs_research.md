# Research: sources/rust/compiler/rustc_hir_analysis/src/hir_ty_lowering/errors.rs

## Purpose

`errors.rs` centralizes diagnostics used by HIR type lowering for associated items, trait objects, prohibited generic arguments, parenthesized `Fn` trait syntax, ambiguous associated paths, and missing required object bindings. It turns lowering/probing failures into structured rustc diagnostics with span labels and suggestions.

## Important APIs and Data Structures

- `report_missing_generic_params` reports generic parameters whose defaults could not be resolved without leaking `Self`.
- `report_internal_fn_trait` handles direct use or manual implementation of `Fn`-family traits and suggests parenthesized `Fn(A) -> B` syntax where appropriate.
- `report_unresolved_assoc_item`, `report_assoc_kind_mismatch`, `report_unresolved_type_relative_path`, and `report_ambiguous_assoc_item_path` cover missing associated types/consts/functions, kind mismatches, enum-variant confusion, ambiguous fully qualified syntax, and visible-trait suggestions.
- `report_ambiguous_inherent_assoc_item` and `report_unresolved_inherent_assoc_item` diagnose inherent associated item lookup conflicts and unsatisfied trait bounds.
- `check_for_required_assoc_items` emits E0191 when `dyn Trait` lacks required associated type/const bindings and coordinates with dyn-compatibility reporting.
- `report_prohibited_generic_args` emits E0109 for generic arguments on paths that do not accept them, optionally extended by `GenericsArgsErrExtend`.
- `prohibit_assoc_item_constraint`, `fn_trait_to_string`, and `assoc_tag_str` are reusable helpers used by generic and bound lowering.
- `GenericsArgsErrExtend` carries context-specific suggestion modes for enum variants, opaque types, primitive types, `Self`, parameters, and duplicate enum/variant generic locations.

## Control Flow

Associated item lookup diagnostics first try the most specific explanation: exact name but wrong associated kind, a close item in the searched trait/supertraits, a close item in one visible trait, or a single available candidate. Type-relative path diagnostics split enum variant mistakes from genuinely ambiguous associated items and can suggest fully qualified syntax using known candidate types and traits.

Inherent associated item diagnostics either report multiple applicable impl candidates or explain why found candidates are unusable due to unsatisfied predicates. The latter formats projection and trait obligations, labels the ADT/trait object/closure locations that failed obligations, and includes candidate type notes when no fulfillment errors exist.

`check_for_required_assoc_items` takes the missing associated items collected during dyn trait lowering, checks for dyn-incompatibility that should supersede binding suggestions, groups names by trait ref, detects shadowing and duplicate names, builds inline or where-clause-oriented suggestions, and avoids overlapping suggestions.

Generic-argument prohibition collects offending argument kinds and path segments, emits E0109, then delegates context-specific notes and edits to `generics_args_err_extend`. Associated item constraint prohibition emits a base "not allowed here" diagnostic and then either suggests turning `T = A` into a direct generic argument, moving `T: Bound` into impl generics, or removing the binding.

## Dependencies

This file depends on HIR path, generic, impl, enum, trait, and associated item nodes; `rustc_middle::ty` associated item metadata, ADT definitions, predicates, and printing; trait selection dyn-compatibility and fulfillment errors; `rustc_errors` structured diagnostics; feature gates; edit-distance name matching; `SortedMap`, `UnordMap`, `FxIndexMap`, and `FxIndexSet`; and custom diagnostics from `crate::errors`.

## Integration Points

Most methods are extension methods on `dyn HirTyLowerer`, so they are called from path lowering, generic argument checking, associated item probing, bound lowering, return type notation lowering, and dyn trait lowering. `generics.rs` uses `prohibit_assoc_item_constraint`; `bounds.rs` uses associated item and return type notation diagnostics; `dyn_trait.rs` relies on required-associated-item and trait-object diagnostics. The helpers also coordinate with lint emission and feature-gate diagnostics.

## Risks

The file contains many heuristic suggestions based on source snippets, HIR parent relationships, visible traits, and accessible spans. These can become stale when syntax, editions, trait aliases, associated const/type-const rules, or inherent associated type behavior changes. Some logic intentionally duplicates method suggestion machinery from type checking, creating maintenance risk. Suggestion overlap checks and macro/context equality are important because malformed multipart suggestions can make diagnostics unusable.

## Test and Build Signals

Signals include UI tests for E0109, E0191, E0220, E0223, E0034, associated item kind mismatches, enum variant path mistakes, missing `Self` in qualified paths, prohibited associated item constraints, `Fn` trait syntax, trait object required bindings, shadowed associated items, and unresolved inherent associated items with unsatisfied bounds. Build signals include successful `rustc_hir_analysis` compilation and stable diagnostic output for suggestion-heavy tests.
