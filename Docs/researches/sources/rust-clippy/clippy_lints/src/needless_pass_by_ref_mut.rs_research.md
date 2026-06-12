# Research: sources/rust-clippy/clippy_lints/src/needless_pass_by_ref_mut.rs

## Purpose
Detects function parameters typed as `&mut T` that are never actually used mutably and suggests removing `mut` from the reference type.

## Important APIs/Data Structures
`NeedlessPassByRefMut` stores configuration, function definitions used as function values, and candidate inputs by `LocalDefId`. `MutablyUsedVariablesCtxt` implements `expr_use_visitor::Delegate`, tracking mutable uses, aliases, async closures, and unsafe contexts.

## Control Flow
`check_fn` skips unsafe, non-Rust ABI, trait, closure, proc-macro, and optionally exported APIs. It filters `&mut` inputs, runs `ExprUseVisitor` on the function body plus closures, then records candidate argument type spans not in the mutably-used set. `check_expr` marks functions whose exact `&mut` signature is used as a value. `check_crate_post` emits suggestions only for unmarked functions.

## Dependencies
Depends on Clippy config, `needless_pass_by_value::requires_exact_signature`, HIR/typeck, effective visibility, expr-use visitor, cfg inheritance, and source map span extension around `mut`.

## Integration Points
Works across a whole crate because call-site/function-value uses are collected before final diagnostics.

## Risks
Alias and async-closure handling is heuristic. Unsafe blocks suppress warnings because reads may imply external mutation. Exported API changes can be semver-sensitive.

## Test/Build Signals
Tests should include closures, async blocks, aliases, unsafe blocks, exported APIs, cfg-gated functions, function pointers, methods, and rustfix suggestions.
