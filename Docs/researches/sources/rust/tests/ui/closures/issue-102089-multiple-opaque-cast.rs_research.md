# Research: sources/rust/tests/ui/closures/issue-102089-multiple-opaque-cast.rs

## Purpose
This source is a focused Rust UI regression for closure capture, call trait, inference, and diagnostic behavior. It targets issue multiple opaque cast regression for issue 102089, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `error_trying_to_destructure_self_in_closure`, `main`. Types/traits: `Example`. Impl blocks cover `Example<'a, T>`. Compiler-facing constructs include `closure parameter or body syntax`. It contains about 1 closure expression(s), which are the main behavioral data structures for capture and call-trait inference.

## Control Flow
The test enters through `main`; then builds closure values, applies expected type or trait obligations, and then calls or stores them to force inference; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure capture, call trait, inference, and diagnostic behavior. Compiletest directives steer the harness with `edition:2021`, `check-pass`. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
Closure tests are sensitive to capture precision, last-use analysis, auto-trait derivation, and the selected call trait.

## Test/Build Signals
`check-pass` indicates the file should type-check without diagnostics.
