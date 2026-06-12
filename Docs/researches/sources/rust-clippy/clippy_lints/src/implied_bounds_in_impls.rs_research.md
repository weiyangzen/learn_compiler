# Research: sources/rust-clippy/clippy_lints/src/implied_bounds_in_impls.rs

## Purpose

`implied_bounds_in_impls.rs` detects redundant bounds in `impl Trait` types when one bound is already a supertrait of another bound in the same `impl Trait`.

## Important APIs/Data Structures

The pass is `ImpliedBoundsInImpls`. Core helpers include `collect_supertrait_bounds`, `find_bound_in_supertraits`, `is_same_generics`, `try_resolve_type`, `check`, and `emit_lint`. `ImplTraitBound` stores span, trait `DefId`, generic args, associated constraints, and explicit super-predicates for a bound.

## Control Flow

`check_generics` inspects predicates whose origin is desugared `impl Trait`, and `check_ty` inspects opaque `impl Trait` type bounds. `check` collects direct supertrait bounds from each trait bound, then checks each explicit trait bound against that set with generic substitution. If a bound is implied and associated type constraints do not make removal unsafe, `emit_lint` suggests removing the redundant bound and, when needed, moving omitted associated constraints onto the implying bound.

## Dependencies

Dependencies include HIR generic bounds, opaque type nodes, where-predicate origins, rustc trait predicates and associated items, `lower_ty`, generic metadata, snippets, multipart suggestions, and diagnostic helpers.

## Integration Points

This complexity lint integrates into late generic/type traversal and is specifically scoped to `impl Trait` bounds rather than arbitrary where clauses.

## Risks

Limitations are explicit: it does not check supertraits transitively. Risk also exists around generic default parameters, associated type constraints, bound modifiers, higher-ranked params, and syntax for removing neighboring `+` tokens.

## Test/Build Signals

Tests should cover simple supertrait redundancy, generic supertraits with matching and nonmatching args, default generic parameters, associated type constraints moved to remaining bounds, constraints that prevent linting, opaque return types, argument-position impl trait predicates, single-bound early return, and non-transitive cases.
