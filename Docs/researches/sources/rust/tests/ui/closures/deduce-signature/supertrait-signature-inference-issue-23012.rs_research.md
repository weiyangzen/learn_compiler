# Research: sources/rust/tests/ui/closures/deduce-signature/supertrait-signature-inference-issue-23012.rs

## Purpose
This source is a focused Rust UI regression for closure signature deduction from expected types, trait objects, impls, or opaque types. It targets supertrait signature inference issue regression for issue 23012, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `receive`, `main`. Types/traits: `Receive`, `Async`. Impl blocks cover `Async<T, E> for Result<T, E>`. Compiler-facing constructs include ``FnOnce` call semantics`, `closure parameter or body syntax`. It contains about 1 closure expression(s), which are the main behavioral data structures for capture and call-trait inference.

## Control Flow
The test enters through `main`; then builds closure values, applies expected type or trait obligations, and then calls or stores them to force inference; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure signature deduction from expected types, trait objects, impls, or opaque types. Compiletest directives steer the harness with `revisions: current next`, `ignore-compare-mode-next-solver (explicit revisions)`, `[next] compile-flags: -Znext-solver`, `check-pass`. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
Closure tests are sensitive to capture precision, last-use analysis, auto-trait derivation, and the selected call trait.

## Test/Build Signals
`check-pass` indicates the file should type-check without diagnostics. Compile flags from directives are `[next] compile-flags: -Znext-solver`.
