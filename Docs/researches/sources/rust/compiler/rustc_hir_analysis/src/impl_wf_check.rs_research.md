# Research: sources/rust/compiler/rustc_hir_analysis/src/impl_wf_check.rs

## Purpose

This pass enforces early well-formedness rules for impl headers. It ensures impl generic parameters are constrained by the self type, trait reference, or where-clauses, and it runs minimal-specialization checks when applicable. These checks happen early to avoid later coherence and specialization ambiguity caused by unconstrained parameters.

## Important APIs and Data Structures

- `check_impl_wf(tcx, impl_def_id, of_trait)` is the main entry point.
- `enforce_impl_lifetime_params_are_constrained` handles lifetime parameters, with backward-compatible leniency unless the lifetime appears in associated type values.
- `enforce_impl_non_lifetime_params_are_constrained` handles type and const parameters and is registered as a query provider.
- Diagnostics use `UnconstrainedGenericParameter`, `E0207`, and `suggest_to_remove_or_use_generic`.
- `constrained_generic_params` (`cgp`) supplies parameter discovery and constraint identification.

## Control Flow

`check_impl_wf` verifies the def kind, first runs the query-backed non-lifetime constraint check, then runs the local lifetime check. If this is a trait impl and `min_specialization` is enabled, it additionally calls `min_specialization::check_min_specialization`.

Both constraint checks lower the impl self type, read generics and predicates, derive an optional impl trait ref, collect parameters that appear in impl inputs, and extend that set with parameters constrained by predicates. The non-lifetime pass rejects any own type or const parameter not in the constrained set. The lifetime pass scans associated type definitions with values, collects lifetime parameters used there, and rejects those that are not constrained by the impl inputs/predicates.

## Dependencies

The file depends on `rustc_middle::ty` queries (`type_of`, `generics_of`, `predicates_of`, `impl_opt_trait_ref`, `impl_trait_ref`, `associated_item_def_ids`), `rustc_hir::DefKind`, local `constrained_generic_params`, local diagnostics, and the nested `min_specialization` module.

## Integration Points

The non-lifetime check is exposed through `Providers::enforce_impl_non_lifetime_params_are_constrained` in `lib.rs`. `check_impl_wf` is part of the broader WF/coherence path for impl items. Its results protect later projection, coherence, and specialization code from ICE-prone unconstrained parameters.

## Risks

The lifetime rule is intentionally a compatibility compromise: unused lifetimes are allowed unless they are observable through associated type values. That means soundness arguments depend on where lifetimes can be projected. Changes to `cgp` parameter detection, lazy normalization, or associated item defaultness can change whether an impl is accepted. Diagnostics also special-case underscore lifetimes and may need updates if HIR/generic ownership changes.

## Test and Build Signals

Important tests include `E0207` for unconstrained type, const, and lifetime params; associated type lifetime uses; impls with projection where-clauses; underscore lifetime suggestions; and min-specialization feature interactions. Build signals include absence of projection ICEs and consistent query results from `enforce_impl_non_lifetime_params_are_constrained`.
