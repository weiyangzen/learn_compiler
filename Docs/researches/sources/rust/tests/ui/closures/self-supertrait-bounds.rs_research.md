# Research: sources/rust/tests/ui/closures/self-supertrait-bounds.rs

## Purpose
This source is a focused Rust UI regression for closure capture, call trait, inference, and diagnostic behavior. It targets self supertrait bounds, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `alias`, `main`. Types/traits: `Confusing`. Compiler-facing constructs include ``Fn` bounds`, `closure parameter or body syntax`. It contains about 2 closure expression(s), which are the main behavioral data structures for capture and call-trait inference. Enabled unstable features: `trait_alias`.

## Control Flow
The test enters through `main`; then builds closure values, applies expected type or trait obligations, and then calls or stores them to force inference; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Feature gates: `trait_alias`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure capture, call trait, inference, and diagnostic behavior. Compiletest directives steer the harness with `check-pass`. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Closure tests are sensitive to capture precision, last-use analysis, auto-trait derivation, and the selected call trait.

## Test/Build Signals
`check-pass` indicates the file should type-check without diagnostics.
