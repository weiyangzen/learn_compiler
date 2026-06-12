# Research: sources/rust/tests/ui/closures/closure-2021-captures-lint-field-projection-ice-119382.rs

## Purpose
This source is a focused Rust UI regression for closure capture, call trait, inference, and diagnostic behavior. It targets closure captures lint field projection ice regression for issue 119382, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `nested`, `main`. Types/traits: `V`. Compiler-facing constructs include `closure parameter or body syntax`. It contains about 1 closure expression(s), which are the main behavioral data structures for capture and call-trait inference.

## Control Flow
The test enters through `main`; then builds closure values, applies expected type or trait obligations, and then calls or stores them to force inference; then expects 3 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure capture, call trait, inference, and diagnostic behavior. Compiletest directives steer the harness with `edition: 2018`, `compile-flags: -Wrust-2021-incompatible-closure-captures`. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Closure tests are sensitive to capture precision, last-use analysis, auto-trait derivation, and the selected call trait.

## Test/Build Signals
Compile flags from directives are `compile-flags: -Wrust-2021-incompatible-closure-captures`. Inline annotations request 3 error(s), 0 warning(s), and 0 note/help marker(s).
