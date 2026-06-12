# Research: sources/rust-clippy/clippy_lints/src/needless_borrows_for_generic_args.rs

## Purpose
Implements `NEEDLESS_BORROWS_FOR_GENERIC_ARGS`, detecting `&value` passed to a generic function or method when the unborrowed value itself satisfies the required trait bounds and can be safely moved or copied.

## Important APIs/Data Structures
`NeedlessBorrowsForGenericArgs` stores a stack of body owner IDs and `PossibleBorrowerMap` instances for MIR-based move-safety checks, plus `msrv`. Key helpers include `needless_borrow_count`, `path_has_args`, `has_ref_mut_self_method`, `is_mixed_projection_predicate`, `referent_used_exactly_once`, and `replace_types`.

## Control Flow
`check_expr` filters to non-expanded address-of expressions used as generic function or method arguments, rejects method receivers and unified-type use sites, identifies the callee and generic parameter being satisfied, then asks `needless_borrow_count` how many nested borrows can be removed. That function rejects trivial-only bounds, mixed projection predicates, non-copy/non-once-used referents, traits with `&mut self` methods unless the referent is a mutable reference, array `IntoIterator` below MSRV, and any replacement that would affect other signature positions. If at least one borrow can be removed, the lint suggests replacing the full borrow chain with the peeled referent snippet.

## Dependencies
This lint depends on Clippy MIR utilities, expression use-site analysis, trait implementation checks, MSRV gates, type inference obligations, rustc generic args/predicates/projections, MIR assignment/use analysis, and snippet extraction.

## Integration Points
Registered with `impl_lint_pass!` and constructed from `Conf`. `check_body_post` pops cached possible-borrower maps at body boundaries, tying MIR cache lifetime to HIR body traversal.

## Risks
The lint's known semantic risk is that `T` and `&T` can implement the same trait differently. The implementation mitigates move and type-inference risks through copy/use-count checks, projection checks, and obligation evaluation, but generic trait behavior can still be subtle. It is sensitive to rustc trait solver and MIR API changes.

## Test/Build Signals
Tests should cover functions and methods with generic trait bounds, nested borrows, copy and non-copy referents, mutable references used once, function-call referents, array `IntoIterator` MSRV, projection predicates, traits with `&mut self`, explicit generic args, method receivers, and body-boundary cache cleanup.
