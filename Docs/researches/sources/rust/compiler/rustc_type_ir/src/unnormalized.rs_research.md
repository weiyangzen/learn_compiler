# Research: sources/rust/compiler/rustc_type_ir/src/unnormalized.rs

## Purpose

`unnormalized.rs` introduces `Unnormalized<I, T>`, a temporary wrapper marking values that may still require type normalization. It is part of an in-progress migration away from scattered `skip_norm_wip` calls toward explicit normalization boundaries for the next trait solver.

## Important APIs and Data Structures

- `Unnormalized<I, T>` stores a wrapped value plus `PhantomData<fn() -> I>` to bind it to an interner for specialized impls.
- Constructors: `new`, `dummy`, and `new_wip` distinguish potentially unnormalized values, known-normal values passed through unnormalized APIs, and migration-only call sites.
- Escape hatches: `skip_normalization` and `skip_norm_wip` return the raw value without normalizing.
- Transformation helpers: `map`, `as_ref`, `map_ref`, and tuple `unzip` preserve the wrapper across projections.
- Specialized impls expose `skip_binder`, clause kind extraction, trait-clause extraction, `self_ty`, trait `def_id`, `polarity`, and `to_host_effect_clause`.

## Control Flow

The wrapper mostly forwards operations while preserving the unnormalized marker. Clause helpers call methods on the wrapped clause and rewrap returned binders or clause kinds. Trait reference conversion maps the bound `TraitRef` into a `HostEffectPredicate`, upcasts the resulting `ClauseKind` through the interner-aware upcast trait, and wraps the produced clause again.

## Dependencies

The file depends on `Interner`, `Binder`, clause and predicate types, `BoundConstness`, `HostEffectPredicate`, `TraitPredicate`, `TraitRef`, `PredicatePolarity`, the `Upcast` trait, inherent type APIs, and the `TypeVisitable_Generic` derive macro.

## Integration Points

This wrapper sits at normalization-sensitive API boundaries such as binder/generic predicate instantiation and trait-clause handling. It integrates with the solver through clause and trait predicate accessors, and with `upcast.rs` for constructing host-effect clauses in the correct interner representation.

## Risks

The migration-only `new_wip` and `skip_norm_wip` methods make it easy to continue bypassing normalization. Using `dummy` for values that are not actually normalized can hide bugs. Specialized accessors use `skip_binder` when extracting ids or polarity, so they assume those fields are binder-invariant. Rewrapping transformed values must preserve the intended normalization obligation.

## Test and Build Signals

Signals include type-system tests around associated type normalization, generic predicates, host-effect clauses, and next-solver paths. Build warnings should shrink as `skip_norm_wip` call sites are removed. Compiler tests that compare normalized versus unnormalized obligations are especially relevant.
