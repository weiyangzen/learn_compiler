# Research: sources/rust/compiler/rustc_hir_analysis/src/collect/predicates_of.rs

## Purpose

This file implements predicate collection queries for items, traits, impls, functions, associated items, opaque types, type parameters, and conditionally const items. It lowers user-written where clauses and inline bounds into `ty::Clause` values, adds selected implicit predicates, handles RPITIT predicate inheritance, separates trait associated type bounds from trait predicates, computes implied supertrait predicates, and extracts const-condition bounds.

## Important APIs and Data Structures

- `predicates_of(tcx, def_id)` returns explicit predicates plus inferred outlives predicates and an implicit `Self: Trait` clause for traits.
- `gather_explicit_predicates_of(tcx, def_id)` lowers user-visible predicates and implicit collection-time predicates.
- `explicit_predicates_of(tcx, def_id)` is the query provider for explicit predicates, with special filtering for traits and const parameter default anon consts.
- `trait_explicit_predicates_and_bounds(tcx, def_id)` returns trait predicates before associated type bounds are filtered out.
- `explicit_super_predicates_of`, `explicit_supertraits_containing_assoc_item`, and `explicit_implied_predicates_of` are filtered supertrait/implied predicate queries.
- `implied_predicates_with_filter(tcx, trait_def_id, filter)` lowers supertrait bounds and matching where clauses under a `PredicateFilter`.
- `assert_only_contains_predicates_from` enforces debug-only shape invariants for filtered predicate lists.
- `type_param_predicates` collects bounds for a specific type parameter or `Self`.
- `const_conditions` gathers `[const]` host-effect conditions for conditionally const items.
- `explicit_implied_const_bounds` converts filtered host-effect clauses into poly trait refs.
- Helpers include `compute_bidirectional_outlives_predicates` and `const_evaluatable_predicates_of`.

## Control Flow

`predicates_of` starts from `explicit_predicates_of`, appends `tcx.inferred_outlives_of`, and for traits appends a dummy-span identity `Self: Trait` predicate so direct trait item use has the expected obligation.

`gather_explicit_predicates_of` has early RPITIT handling. Trait-side RPITITs inherit parent function predicates using identity args and add bidirectional outlives clauses for duplicated opaque lifetimes. Impl-side RPITITs instantiate the trait associated predicates onto the impl trait ref args. Delegation items can inherit predicates from their delegation signature.

For normal HIR nodes, the function creates an `ItemCtxt`, preserves insertion order with `FxIndexSet`, and lowers:

- trait self bounds such as `trait Foo: Bar`;
- default impl assumptions like `SelfTy: Trait`;
- implicit `Sized` and default trait bounds for type parameters;
- `ConstArgHasType` predicates for const parameters;
- `where Ty:` as either a skipped param well-formedness no-op or a dummy `WellFormed` predicate;
- normal bound predicates via `lower_bounds`;
- lifetime outlives predicates;
- unstable feature bound attributes.

When `generic_const_exprs` is enabled, `const_evaluatable_predicates_of` scans existing predicates plus impl headers or function signatures for unevaluated consts and adds `ConstEvaluatable` clauses, skipping const parameter defaults and type consts where appropriate. Impl predicates are then reordered by `setup_constraining_predicates` to support constraining parameter analysis. Opaque types get bidirectional outlives predicates to keep duplicated lifetimes synchronized.

`explicit_predicates_of` treats traits specially by filtering associated type bounds out of the trait predicate list; those bounds are expected to be served by `explicit_item_bounds`. For anon const defaults under generic const expressions, it compensates for the altered `generics_of` parent by returning filtered parent predicates while dropping forward `ConstArgHasType` clauses.

`implied_predicates_with_filter` lowers trait supertraits and matching where clauses, adds implicit self bounds when the filter allows them, forces recursive lowering of immediate positive supertraits to detect cycles early, and validates filter invariants. `type_param_predicates` uses similar probing to find only bounds relevant to a specific parameter or associated item lookup.

`const_conditions` and `explicit_implied_const_bounds` use `PredicateFilter::ConstIfConst` or `SelfConstIfConst` to extract `[const]` host-effect clauses from where clauses, supertraits, associated type bounds, RPITITs, and parent conditionally-const items.

## Dependencies

- `ItemCtxt` and `HirTyLowerer` for HIR-to-ty lowering.
- `explicit_item_bounds_with_filter` from `item_bounds.rs` for const implied bounds on associated/opaque/RPITIT items.
- `rustc_middle::ty` predicate, clause, trait ref, binder, generic args, const, visitor, and param-env types.
- HIR generics, where predicates, trait/impl/function/opaque item shapes, attributes, and `find_attr`.
- `crate::constrained_generic_params` for impl predicate ordering.
- `crate::delegation::inherit_predicates_for_delegation_item` for delegated function signatures.
- Feature flags for `generic_const_exprs` and conditionally const trait support.

## Integration Points

- Registered by `collect.rs` as providers for `predicates_of`, `explicit_predicates_of`, trait explicit predicates, supertrait/implied predicates, type parameter predicates, const conditions, and const implied bounds.
- `item_bounds.rs` consumes `trait_explicit_predicates_and_bounds` before associated type predicates are filtered out.
- `ItemCtxt::probe_ty_param_bounds` in `collect.rs` calls `type_param_predicates` during HIR type lowering of associated item paths.
- `generics_of.rs` anon const default behavior is paired with the special anon-const branch in `explicit_predicates_of`.
- Trait solver, type checking, impl well-formedness, associated type bound checking, const trait checking, and generic const expression checking all consume these predicates.

## Risks

- Predicate ordering is user-visible in UI diagnostics and semantically important for constraining impl parameters.
- Splitting associated type bounds out of trait predicates must remain synchronized with `item_bounds.rs`; otherwise bounds may be duplicated, lost, or cause solver cycles.
- RPITIT predicate inheritance and lifetime synchronization rely on precise generic arg rebasing and duplicated lifetime mapping.
- Const evaluatable predicate collection can easily over-constrain defaults or type consts, so skip rules are important.
- Filtered queries rely on strict clause-shape invariants checked only in debug builds.
- Parent predicate compensation for const parameter default anon consts is tied to `generics_of` parent truncation and can ICE if `ConstArgHasType` filtering is wrong.

## Test/Build Signals

- UI tests for where clauses, inline generic bounds, trait self bounds, default impls, const parameter predicates, lifetime outlives predicates, and unstable feature bounds signal normal predicate lowering.
- RPITIT, async trait, opaque lifetime capture, and impl trait in trait tests signal the special inheritance and bidirectional outlives paths.
- Associated type bound tests signal the trait predicate filtering boundary with `item_bounds.rs`.
- Generic const expression tests involving unevaluated consts, const defaults, and impl/function signatures signal `const_evaluatable_predicates_of`.
- Const trait and `[const]` bound tests signal `const_conditions` and `explicit_implied_const_bounds`.
- Debug assertion failures from `assert_only_contains_predicates_from`, trait solver cycles, or changed predicate order in UI output are direct regression indicators.
