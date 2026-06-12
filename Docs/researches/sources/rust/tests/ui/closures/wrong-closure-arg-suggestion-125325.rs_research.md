# Research: sources/rust/tests/ui/closures/wrong-closure-arg-suggestion-125325.rs

## Purpose
This source is a focused Rust UI regression for closure capture, call trait, inference, and diagnostic behavior. It targets wrong closure arg suggestion regression for issue 125325, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `assoc_func`, `func`, `test_func`, `external_fn`, `external_method`, `take`, `main`. Types/traits: `S`, `Counter`. Impl blocks cover `S`, `Fn()) -> usize`, `Counter`. Compiler-facing constructs include ``FnMut` call semantics`, ``Fn` bounds`, `closure return type checking`, `closure parameter or body syntax`, `borrowed capture diagnostics`. It contains about 4 closure expression(s), which are the main behavioral data structures for capture and call-trait inference.

## Control Flow
The test enters through `main`; then builds closure values, applies expected type or trait obligations, and then calls or stores them to force inference; then expects 8 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Imports: `aux::{P, PIter, to_fn}`. External crates: `wrong_closure_arg_suggestion_aux`. Auxiliary builds: `wrong-closure-arg-suggestion-aux.rs`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure capture, call trait, inference, and diagnostic behavior. Compiletest directives steer the harness with `aux-build:wrong-closure-arg-suggestion-aux.rs`. The auxiliary crate(s) must be built before this test so cross-crate metadata is available. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Closure tests are sensitive to capture precision, last-use analysis, auto-trait derivation, and the selected call trait.

## Test/Build Signals
Inline annotations request 8 error(s), 0 warning(s), and 0 note/help marker(s). Auxiliary artifacts `wrong-closure-arg-suggestion-aux.rs` must build first.
