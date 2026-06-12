# Research: sources/rust/tests/ui/closures/binder/async-closure-with-binder.rs

## Purpose
This source is a focused Rust UI regression for closure type binders and higher-ranked closure syntax. It targets async closure with binder, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Compiler-facing constructs include `higher-ranked binders`, `async closure syntax`, `closure parameter or body syntax`. It contains about 1 closure expression(s), which are the main behavioral data structures for capture and call-trait inference. Enabled unstable features: `closure_lifetime_binder`.

## Control Flow
The test enters through `main`; then builds closure values, applies expected type or trait obligations, and then calls or stores them to force inference; then parses explicit closure binders before lowering them into late-bound region/type/const obligations; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Feature gates: `closure_lifetime_binder`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure type binders and higher-ranked closure syntax. Compiletest directives steer the harness with `edition:2021`, `check-pass`. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Closure tests are sensitive to capture precision, last-use analysis, auto-trait derivation, and the selected call trait.

## Test/Build Signals
`check-pass` indicates the file should type-check without diagnostics.
