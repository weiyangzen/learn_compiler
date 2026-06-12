# Research: sources/rust/src/tools/clippy/clippy_lints/src/needless_borrows_for_generic_args.rs

## Purpose
Implements `NEEDLESS_BORROWS_FOR_GENERIC_ARGS`, removing `&` when a borrowed value itself satisfies the generic trait bounds expected by a function or method argument.

## Important APIs/Data Structures
`NeedlessBorrowsForGenericArgs` stores a stack of `PossibleBorrowerMap`s keyed by body owner plus `Msrv`. `needless_borrow_count` performs trait-bound, use-site, MIR, and move-safety checks. Helpers include `path_has_args`, `has_ref_mut_self_method`, `is_mixed_projection_predicate`, `referent_used_exactly_once`, and `replace_types`.

## Control Flow
`check_expr` identifies address-of expressions used as generic function or method arguments with a defined generic parameter type. It calls `needless_borrow_count` to peel one or more references if the referent satisfies predicates, the generic parameter appears safely in the signature, moving is safe, projections normalize consistently, and MSRV permits array `IntoIterator`. It suggests replacing the whole borrowed expression with the peeled referent. `check_body_post` clears cached MIR borrower maps.

## Dependencies
Uses type inference obligations, trait selection, MIR borrower analysis, expression use-site analysis, MSRV, type utilities, rustc predicates/projections, snippets, and diagnostics.

## Integration Points
Registered via `impl_lint_pass!` as a late expression lint. It integrates tightly with rustc typeck, MIR, and trait query APIs.

## Risks
Trait implementations for `T` and `&T` may differ, so removing a borrow can change semantics. The code mitigates with conservative checks around mutable self methods, moves, projections, and generic signature occurrences.

## Test/Build Signals
Tests should cover function and method arguments, multiple borrow layers, non-generic arguments, explicit generic args, Copy/non-Copy referents, mutable references used once, call temporaries, projection predicates, `IntoIterator` arrays under MSRV, and traits with `&mut self` methods.
