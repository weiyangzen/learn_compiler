# Research: sources/rust/tests/ui/closures/closure-expected-type/expect-region-supply-region.rs

## Purpose
This source is a focused Rust UI regression for closure capture, call trait, inference, and diagnostic behavior. It targets expect region supply region, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `closure_expecting_bound`, `closure_expecting_free`, `expect_bound_supply_nothing`, `expect_bound_supply_bound`, `expect_free_supply_nothing`, `expect_free_supply_bound`, `expect_free_supply_named`, `main`. Compiler-facing constructs include ``FnOnce` call semantics`, `closure parameter or body syntax`, `borrowed capture diagnostics`. It contains about 5 closure expression(s), which are the main behavioral data structures for capture and call-trait inference.

## Control Flow
The test enters through `main`; then builds closure values, applies expected type or trait obligations, and then calls or stores them to force inference; then expects 2 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure capture, call trait, inference, and diagnostic behavior. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Closure tests are sensitive to capture precision, last-use analysis, auto-trait derivation, and the selected call trait.

## Test/Build Signals
Inline annotations request 2 error(s), 0 warning(s), and 0 note/help marker(s).
