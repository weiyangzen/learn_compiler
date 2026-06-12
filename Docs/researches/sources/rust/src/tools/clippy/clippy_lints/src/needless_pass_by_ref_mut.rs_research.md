# Research: sources/rust/src/tools/clippy/clippy_lints/src/needless_pass_by_ref_mut.rs

## Purpose
Detects function parameters typed as `&mut T` that are never actually used mutably, suggesting `&T` instead when changing the signature is acceptable.

## Important APIs/data structures
`NeedlessPassByRefMut` stores configuration, functions whose definition is used as a value, and candidate mutable-reference parameter types by function. `MutablyUsedVariablesCtxt` implements `expr_use_visitor::Delegate` to track mutable borrows, mutations, aliases, unsafe-block uses, closure captures, and async closure layers.

## Control flow
`check_fn` skips expansions, unsafe/external-signature/trait functions, exported APIs when configured, and non-`&mut` or ignored parameters. It visits the body and nested closures, expands alias chains, and records unused `mut` candidates. `check_expr` marks functions whose exact `&mut` signature is required when passed as values. `check_crate_post` emits diagnostics only for candidates not marked required.

## Dependencies
Uses rustc HIR function metadata, ABI and visibility checks, Clippy config, `ExprUseVisitor`, typeck mutability, closure HIR lookup, cfg inheritance, and source-map span extension around `mut`.

## Integration points
The lint is stateful across the crate because it must wait until all expression uses can rule out signature changes. It shares exact-signature logic with `needless_pass_by_value`.

## Risks
Alias tracking, async lowering, unsafe blocks, and function-item coercions are subtle and bias toward false negatives. Suggestion applicability is unspecified because API and cfg changes may require coordinated edits.

## Test/build signals
Tests should exercise plain reads, mutable borrows, projections, aliases, closures, async closures, unsafe blocks, exported APIs, cfg-gated functions, and passing functions as values.
