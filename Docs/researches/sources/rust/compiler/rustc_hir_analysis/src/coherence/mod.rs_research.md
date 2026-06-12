# Research: sources/rust/compiler/rustc_hir_analysis/src/coherence/mod.rs

## Purpose

`coherence/mod.rs` coordinates Rust trait and inherent impl coherence checks. It wires query providers, checks each local trait's impls for overlap and per-impl restrictions, rejects illegal explicit impls of compiler-controlled traits, enforces marker trait emptiness, and detects overlap with automatic dyn-object impls.

## Important APIs/Data Structures

- Submodules are `builtin`, `inherent_impls`, `inherent_impls_overlap`, `orphan`, and `unsafety`.
- `provide` installs query providers for `coherent_trait`, inherent impl maps and checks, `coerce_unsized_info`, and `orphan_check_impl`.
- `coherent_trait(tcx, def_id)` is the central trait coherence query for one trait.
- `check_impl`, `enforce_trait_manually_implementable`, `enforce_empty_impls_for_marker_traits`, and `check_object_overlap` provide local validation steps.

## Control Flow

`provide` fills the rustc query provider table with coherence-related functions. `coherent_trait` gets all local impls for a trait, returns early when there are none, and otherwise first forces `specialization_graph_of` to detect trait impl overlap. It then loops over each impl, extracts the `ImplTraitHeader`, and chains checks for manually implementable traits, marker traits, negative auto-trait always-applicable restrictions, dyn-object overlap, impl unsafety, orphan rules, and builtin trait-specific rules.

`enforce_trait_manually_implementable` rejects explicit impls of `Freeze` without its feature, traits marked `deny_explicit_impl`, always-applicable specialization traits without a specialization feature, and traits whose implementation restriction excludes the impl. `enforce_empty_impls_for_marker_traits` rejects associated items in impls of marker traits that themselves define associated items. `check_object_overlap` rejects impls like `impl Super for dyn Sub` when the object type already automatically implements the target supertrait.

## Dependencies

The module depends on rustc query providers, local trait impl tables, specialization graphs, trait definitions, lang items, feature gates, dyn compatibility checks, supertrait elaboration, diagnostics, and the local coherence submodules. It also calls `check::always_applicable` for negative auto-trait impl validation.

## Integration Points

`lib.rs` calls `coherence::provide` and later forces `coherent_trait` for relevant traits, `crate_inherent_impls_validity_check`, and `crate_inherent_impls_overlap_check`. WF checking also forces `coherent_trait` before validating some impl and associated item obligations to avoid misleading downstream errors. Builtin trait checks and orphan checking are sequenced here as part of one per-trait coherence result.

## Risks

Coherence ordering is delicate: overlap, orphan, unsafety, builtin, and object-overlap checks all contribute to whether impls are accepted. Early returns or skipped checks can produce unsound duplicate impls, illegal impls of internal traits, ambiguous marker trait items, or dyn-object method unsoundness. Feature-gate checks must preserve existing diagnostics and special error codes, especially for `Unsize`.

## Test/Build Signals

Build signals include successful provider registration and no query cycles when `coherent_trait` is forced from WF or analysis. Test signals should cover overlapping trait impls via specialization graph, explicit impl denial for `Freeze` and `Unsize`, restricted traits, marker trait impl items, negative auto-trait impls, object overlap with dyn supertraits, orphan failures, unsafe trait impl diagnostics, and builtin trait hooks.
