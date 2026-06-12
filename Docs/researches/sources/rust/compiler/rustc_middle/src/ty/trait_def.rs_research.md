# Research: sources/rust/compiler/rustc_middle/src/ty/trait_def.rs

## Purpose
This file defines trait metadata and the indexing used to find trait impls efficiently. It records trait-level flags, restrictions, specialization policy, and query providers for trait and impl enumeration.

## Important APIs/data structures
`TraitDef` stores the trait `DefId`, implementation restriction, safety, constness, paren-sugar flag, auto/marker/coinductive/fundamental flags, method-dispatch skip flags, specialization kind, must-implement-one-of metadata, dyn-incompatibility override, and explicit-impl denial flag.

`TraitSpecializationKind` distinguishes normal traits, unsafe specialization markers, and always-applicable specialization traits. `ImplRestrictionKind` models unrestricted or module-restricted implementations and provides `is_allowed_in`, `expect_span`, and `restriction_path`. `TraitImpls` stores blanket impls separately from non-blanket impls indexed by `SimplifiedType`.

## Control flow
`TyCtxt::for_each_relevant_impl` always visits blanket impls first, then uses `fast_reject::simplify_type` to select non-blanket impl buckets. If simplification fails, it conservatively scans all non-blanket impls. `non_blanket_impls_for_ty` uses the same simplified-key idea but returns only exact bucket matches. `trait_impls_of_provider` combines upstream crate impls for non-local traits with local impls, classifying each impl by simplified self type. Incoherent impl lookup is guarded by `RustcHasIncoherentInherentImpls`.

## Dependencies
The file depends on HIR definition kinds and attributes, `fast_reject` simplification, specialization graph code, crate-store queries, local HIR item iteration, and diagnostic path formatting helpers.

## Integration points
Trait selection and coherence use these indexes to avoid scanning every impl. Specialization uses `TraitDef::ancestors`. Diagnostics and restriction checks use `ImplRestrictionKind` for error paths and spans. Query provider registration elsewhere wires `trait_impls_of_provider`, `traits_provider`, and related functions into `TyCtxt`.

## Risks
The simplified-type key must match how impls are inserted and queried; mismatches can miss candidate impls or cause excessive scanning. Current-crate versus upstream handling matters for incremental behavior. Restriction path formatting must avoid ambiguous crate-relative output.

## Test/build signals
Relevant tests include coherence, specialization, blanket impl selection, trait object compatibility overrides, marker/auto traits, impl restrictions, method dispatch edition behavior, and incremental tests involving trait impl discovery.
