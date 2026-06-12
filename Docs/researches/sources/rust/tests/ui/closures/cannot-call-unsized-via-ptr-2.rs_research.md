# Research: sources/rust/tests/ui/closures/cannot-call-unsized-via-ptr-2.rs

## Purpose
This source is a focused Rust UI regression for closure capture, call trait, inference, and diagnostic behavior. It targets cannot call unsized via ptr regression for issue 2, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Compiler-facing constructs include `closure parameter or body syntax`. It contains about 2 closure expression(s), which are the main behavioral data structures for capture and call-trait inference. Enabled unstable features: `unsized_fn_params`.

## Control Flow
The test enters through `main`; then builds closure values, applies expected type or trait obligations, and then calls or stores them to force inference; then expects 2 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Feature gates: `unsized_fn_params`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure capture, call trait, inference, and diagnostic behavior. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Closure tests are sensitive to capture precision, last-use analysis, auto-trait derivation, and the selected call trait.

## Test/Build Signals
Inline annotations request 2 error(s), 0 warning(s), and 0 note/help marker(s).
