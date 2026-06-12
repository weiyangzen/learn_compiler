# Research: sources/rust/compiler/rustc_middle/src/ty/structural_impls.rs

## Purpose

This file provides hand-written and macro-generated structural implementations for common rustc middle type-system values. It covers `Debug`, `Lift`, `TypeFoldable`, `TypeSuperFoldable`, `TypeVisitable`, and `TypeSuperVisitable` behavior for values that either wrap interned data or need rustc-specific traversal semantics.

The purpose is to make core types participate correctly in interner lifting, type folding, type visiting, debug output, and recursive structural traversal while preserving arena interning and avoiding unnecessary allocation.

## Important APIs and Data Structures

- `Debug` impls cover `TraitDef`, `AdtDef`, `UpvarId`, adjustments, late-param regions, `Ty`, params, predicates, clauses, const expressions, consts, generic args, and regions.
- Macro invocations `TrivialLiftImpls!`, `TrivialTypeTraversalImpls!`, and `TrivialTypeTraversalAndLiftImpls!` declare simple types whose lift/traversal behavior is atomic.
- `Lift<TyCtxt<'tcx>> for Option<T>` and `Lift for Term<'a>` lift nested values into a target `TyCtxt`.
- `TypeFoldable` and `TypeVisitable` impls are provided for `Pattern`, `Ty`, `Region`, `Predicate`, `Clause`, `Clauses`, `Const`, `ValTree`, `ErrorGuaranteed`, `TyAndLayout`, `Spanned<T>`, lists, and others.
- `TypeSuperFoldable` and `TypeSuperVisitable` for `Ty`, `Predicate`, `Clauses`, and `Const` define recursive traversal below the top-level visitor/folder dispatch.
- `list_fold!` generates list folding impls that rebuild interned lists with the appropriate `TyCtxt` constructors.

## Control Flow

Debug impls either format directly or enter `ty::tls::with` to access the active `TyCtxt` and `FmtPrinter`. `Ty` debug delegates to its kind with `with_no_trimmed_paths`; `Const` debug prints concrete values compactly and falls back to verbose `ConstKind`; const expressions format each expression operator with typed arguments.

For folding, top-level `TypeFoldable` impls usually delegate to folder hooks such as `fold_ty`, `fold_region`, `fold_const`, `fold_predicate`, and `fold_clauses`. Super-fold implementations perform one recursive layer. `Ty::try_super_fold_with` and `Ty::super_fold_with` match each `TyKind`, fold child fields that can contain types/regions/consts, and reuse the original `Ty` if the reconstructed kind is unchanged; otherwise they intern a new kind through `folder.cx().mk_ty_from_kind`.

`TypeSuperVisitable for Ty` mirrors the fold structure and short-circuits through `try_visit!` where multiple children exist. Atomic variants return visitor output immediately. `Predicate` super-folding delegates to derived folding of `PredicateKind` because there are fewer profitable handwritten fast paths, then reuses or interns the predicate with `reuse_or_mk_predicate`. `Clause` folding is implemented by folding its predicate form and converting back with `expect_clause`.

`Const` super-folding and visiting match `ConstKind`, recursively handling unevaluated consts, concrete values, const expressions, and errors while treating params, inference vars, bound consts, and placeholders as leaves. `ValTree` folding clones the inner valtree kind, folds it, and interns a new valtree only when changed. `Spanned<T>` folds or visits both node and span.

## Dependencies

The file depends on the `ty` module's core aliases and traits, `rustc_type_ir` folding/visiting traits and `ConstKind`, MIR types such as `PlaceElem`, ABI layout types, HIR namespaces and local IDs, spans, and the printer module for debug rendering. It also relies on crate-level macros for trivial lift and traversal impls.

## Integration Points

These impls are foundational for any code that folds, visits, lifts, or debug-prints rustc middle types: inference, trait solving, normalization, canonicalization, borrow checking, MIR transformations, diagnostics, query caching, and serialization-adjacent workflows. The reuse-on-unchanged pattern integrates with interning to preserve pointer identity and avoid allocation churn. The `Debug` impls integrate with the pretty printer and TLS `TyCtxt`, affecting logs, diagnostics, and assertion output.

## Risks

Traversal omissions are the main risk. If a type variant contains a foldable child but the super-fold or super-visit impl treats it as atomic, substitutions, region erasure, normalization, or visitor-based analyses can silently miss data. Conversely, folding fields that should remain identity-like can change semantics or allocate unnecessarily. The `Clause` folding path is noted as "wonky" because it depends on predicate folding preserving clause-ness. Debug impls that use TLS require an active compiler context; misuse outside TLS can fail. New enum variants require careful structural classification, even when the compiler catches non-exhaustive matches.

## Test and Build Signals

Build exhaustiveness catches many new `TyKind` and `ConstKind` variants. Runtime signals come from folding/visiting-heavy tests: normalization, region erasure, substitution, canonicalization, const generics, pattern types, predicate folding, and MIR analyses. Debug output changes surface in UI diagnostics, logging-based tests, or assertions. Performance regressions may show up if unchanged values stop being reused and interning allocations increase.
