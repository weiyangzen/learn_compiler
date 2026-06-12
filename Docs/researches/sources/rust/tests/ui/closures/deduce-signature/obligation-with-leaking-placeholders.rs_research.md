# Research: sources/rust/tests/ui/closures/deduce-signature/obligation-with-leaking-placeholders.rs

## Purpose
This source is a focused Rust UI regression for closure signature deduction from expected types, trait objects, impls, or opaque types. It targets obligation with leaking placeholders, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `needs_foo`, `main`. Types/traits: `Foo`, `Wrap`. Impl blocks cover `Foo<'a> for Wrap<T> where T: Fn(&'a i32)`. Compiler-facing constructs include ``Fn` bounds`, `higher-ranked binders`, `closure parameter or body syntax`. It contains about 1 closure expression(s), which are the main behavioral data structures for capture and call-trait inference.

## Control Flow
The test enters through `main`; then builds closure values, applies expected type or trait obligations, and then calls or stores them to force inference; then relies on the UI harness to compare the observed compiler output with checked-in expectations.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure signature deduction from expected types, trait objects, impls, or opaque types. Compiletest directives steer the harness with `revisions: current next`, `ignore-compare-mode-next-solver (explicit revisions)`, `[next] compile-flags: -Znext-solver`. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
Closure tests are sensitive to capture precision, last-use analysis, auto-trait derivation, and the selected call trait.

## Test/Build Signals
Compile flags from directives are `[next] compile-flags: -Znext-solver`.
