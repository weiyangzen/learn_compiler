# Research: sources/rust/src/tools/clippy/clippy_lints/src/borrow_deref_ref.rs

## Purpose
This file implements `BORROW_DEREF_REF`, warning on redundant immutable reborrows such as `&*x` where `x` is already an immutable reference.

## Important APIs/Data Structures
The pass is declared with `declare_lint_pass!(BorrowDerefRef => [BORROW_DEREF_REF])`. Helper `potentially_bound_to_mutable_ref` detects `let ref mut` binding contexts that could make simplification unsafe.

## Control Flow
`check_expr` matches `&*target`, rejects nested deref forms, macro/proc-macro expansions, mutable coercions without mutable source, parent contexts better handled by `DEREF_ADDROF`, non-temporary values that may bind mutably, and closure upvar cases where shortening borrows can change behavior. It suggests removing `&*`, and optionally suggests `&**target` when the inner type implements `Deref`.

## Dependencies
It depends on the `reference::DEREF_ADDROF` lint, Clippy diagnostics, source text helpers, trait checks, parent/closure/upvar/mutability utilities, rustc HIR expression APIs, MIR mutability, rustc type APIs, and applicability.

## Integration Points
The lint runs as a late pass and coordinates with the deref-addrof lint to avoid duplicate or conflicting diagnostics.

## Risks
The lint has known semantic edge cases around distinct temporary references and borrow shortening. The implementation contains several guards to avoid changing mutable binding, closure capture, and coercion behavior.

## Test/Build Signals
Tests should cover plain `&*ref`, mutable contexts, parent deref/addrof cases, closure upvars, temporary versus named values, types implementing `Deref`, proc macros, and the known address-distinction false-negative scenario.
