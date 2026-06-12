# Research: sources/rust/tests/ui/closures/capture-unsized-by-move.rs

## Purpose
This source is a focused Rust UI regression for closure capture, call trait, inference, and diagnostic behavior. It targets capture unsized by move, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `f`. Compiler-facing constructs include `move closure captures`, `closure parameter or body syntax`, `moves from captured upvars`. It contains about 1 closure expression(s), which are the main behavioral data structures for capture and call-trait inference. Enabled unstable features: `unsized_fn_params`.

## Control Flow
The test enters through `f`; then builds closure values, applies expected type or trait obligations, and then calls or stores them to force inference; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Feature gates: `unsized_fn_params`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure capture, call trait, inference, and diagnostic behavior. Compiletest directives steer the harness with `compile-flags: --crate-type=lib`. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Closure tests are sensitive to capture precision, last-use analysis, auto-trait derivation, and the selected call trait.

## Test/Build Signals
Compile flags from directives are `compile-flags: --crate-type=lib`. Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s).
