# Research: sources/rust/tests/ui/closures/auxiliary/wrong-closure-arg-suggestion-aux.rs

## Purpose
This source is a focused Rust UI regression for closure capture, call trait, inference, and diagnostic behavior. It targets wrong closure arg suggestion aux, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `map`, `flat_map`, `to_fn`. Types/traits: `P`, `Map`, `PIter`. Impl blocks cover `PIter for P`. Compiler-facing constructs include ``Fn` bounds`.

## Control Flow
The test enters through `map`; then relies on the UI harness to compare the observed compiler output with checked-in expectations.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure capture, call trait, inference, and diagnostic behavior. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
The main risk is that this reduced regression no longer reaches the intended compiler path after nearby language or diagnostic changes.

## Test/Build Signals
The expected signal is stable compiletest output for this UI fixture, including success or diagnostics captured by the harness.
