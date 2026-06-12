# Research: sources/rust/tests/ui/closures/binder/bounds-on-closure-type-binders.rs

## Purpose
This source is a focused Rust UI regression for closure type binders and higher-ranked closure syntax. It targets bounds on closure type binders, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Types/traits: `Trait`. Compiler-facing constructs include `higher-ranked binders`, `closure parameter or body syntax`. It contains about 1 closure expression(s), which are the main behavioral data structures for capture and call-trait inference. Enabled unstable features: `non_lifetime_binders`, `closure_lifetime_binder`.

## Control Flow
The test enters through `main`; then builds closure values, applies expected type or trait obligations, and then calls or stores them to force inference; then parses explicit closure binders before lowering them into late-bound region/type/const obligations; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Feature gates: `non_lifetime_binders`, `closure_lifetime_binder`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure type binders and higher-ranked closure syntax. Compiletest directives steer the harness with `check-fail`. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Closure tests are sensitive to capture precision, last-use analysis, auto-trait derivation, and the selected call trait.

## Test/Build Signals
Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s).
