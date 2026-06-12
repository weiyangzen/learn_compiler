# Research: sources/rust/src/librustdoc/clean/simplify.rs

## Purpose

`simplify.rs` rewrites cleaned generic predicates into prettier, more source-like forms. It compensates for the fact that cross-crate inlining and trait-solver data often expose predicates as normalized lists rather than as the compact bounds a user wrote.

The module focuses on where-clause consolidation, associated-type equality merging, implicit `Sized` handling, `?Sized` insertion, and moving likely parameter-attached bounds from where clauses back onto generic parameter declarations.

## Important APIs and Data Structures

`where_clauses(tcx, clauses)` partitions a `ThinVec<WherePredicate>` into type bounds, lifetime bounds, and equality predicates. It preserves insertion order with `FxIndexMap`, merges duplicate bound predicates for the same type, and tries to fold equality predicates into trait bounds.

`merge_bounds(tcx, bounds, trait_did, assoc, rhs)` is the core merger. It searches a mutable list of `GenericBound`s for a trait bound whose trait is the same as or a supertrait of the equality's trait, then adds an `AssocItemConstraintKind::Equality` to the bound's final path segment. Parenthesized `Fn`-style bounds are handled by setting or checking the output type. Return type notation deliberately refuses merging.

`trait_is_same_or_supertrait` recursively walks explicit super predicates to decide whether an associated item equality from one trait can be expressed as a constraint on another bound.

`sized_bounds(cx, generics)` removes explicit `Sized` bounds that should be implicit for type parameters, suppresses `MetaSized`, and appends `?Sized` bounds for type parameters that lacked a `Sized` predicate.

`move_bounds_to_generic_parameters(generics)` drains where predicates and moves bounds like `where T: Trait` onto `T: Trait` when `T` is a generic parameter, and moves lifetime outlives predicates like `where 'a: 'b` onto the lifetime parameter.

## Control Flow

`where_clauses` first partitions predicates by variant. `BoundPredicate`s are grouped by cleaned `Type`; `RegionPredicate`s are stored separately; `EqPredicate`s are kept as `(lhs, rhs)` pairs.

It then iterates over equality predicates and attempts to merge each one into the matching self-type's trait bounds. Successful merges are removed from the equality list; unsuccessful ones remain as explicit `WherePredicate::EqPredicate`.

Finally, it reconstructs a single `ThinVec` in the order lifetime predicates, grouped type predicates, then remaining equality predicates.

`sized_bounds` makes one pass over `where_predicates`, retaining only predicates that should remain explicit. It records type params with explicit `Sized`, removes `Sized` and `MetaSized` predicates from the where list, then scans declared type params and pushes a `?Sized` predicate for each param not recorded as sized.

`move_bounds_to_generic_parameters` drains `where_predicates`. Matching type or lifetime predicates are merged into the relevant `GenericParamDefKind`; non-matching predicates are pushed back into a replacement where list.

## Dependencies

This module depends on the cleaned AST from `crate::clean`, especially `GenericBound`, `GenericArgs`, `AssocItemConstraint`, `AssocItemConstraintKind`, `WherePredicate`, `Generics`, `GenericParamDef`, `GenericParamDefKind`, `Type`, and `Lifetime`.

It uses `TyCtxt` to inspect supertrait predicates and language items through methods such as `explicit_super_predicates_of`. `DocContext` is needed for constructing `Sized` and `?Sized` bounds via `GenericBound::maybe_sized`.

The file uses `ThinVec`, `FxIndexMap`, and `UnordSet` for compact storage, stable ordering, and unordered membership tracking.

## Integration Points

`clean/mod.rs` calls `simplify::sized_bounds` and `simplify::where_clauses` after cleaning middle-type generics. It also calls `simplify::merge_bounds` while reconstructing `impl Trait` projection constraints, and `simplify::move_bounds_to_generic_parameters` for cross-crate associated items.

These transformations directly affect rendered signatures. For example, they can turn `where T: Trait, <T as Trait>::Assoc = U` into `where T: Trait<Assoc = U>` and can render generic parameters with bounds instead of verbose where clauses.

The module also hides new sizedness implementation details by dropping `MetaSized` from output.

## Risks

The transformations are heuristic and can produce a plausible form different from the user's original source. The comments explicitly note there is no guarantee that moved bounds were written on the parameter rather than in a where clause.

`merge_bounds` assumes projection data has a trait and unwraps `lhs.trait_` at its call site in `where_clauses`. If projection cleaning ever produces an inherent associated type equality here, that path would need adjustment.

Supertrait recursion has no explicit visited set. Rust trait graphs should avoid cycles at this level, but changes to predicate data or erroneous inputs could make recursion risky.

Parenthesized `Fn` output merging asserts equality if an output already exists. A mismatch would panic rather than leave the equality predicate explicit.

`sized_bounds` currently adds `?Sized` to every type parameter not recorded as `Sized`, matching rustdoc's rendering needs for middle predicates. Incorrect predicate input can therefore create noisy or inaccurate bounds.

## Test and Build Signals

There are no tests in this file. The behavior is covered indirectly by rustdoc rendering tests for generics, associated type constraints, `?Sized`, trait aliases, inlined cross-crate items, and `impl Trait`.

Useful signals include stable where-clause rendering, absence of leaked `MetaSized` bounds, correct display of `Fn() -> Output` style bounds, and no panics in associated-type equality simplification during rustdoc builds.

