# Research: sources/rust/tests/ui/closures/many-closures.rs

## Purpose
This source is a focused Rust UI regression for closure capture, call trait, inference, and diagnostic behavior. It targets many closures, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `function_with_closures`, `main`. Macros: `go_bacterial`, `create_closure`, `create_function_with_closures`. Compiler-facing constructs include `move closure captures`, `closure parameter or body syntax`, `moves from captured upvars`. It contains about 1 closure expression(s), which are the main behavioral data structures for capture and call-trait inference.

## Control Flow
The test enters through `main`; then builds closure values, applies expected type or trait obligations, and then calls or stores them to force inference; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure capture, call trait, inference, and diagnostic behavior. Compiletest directives steer the harness with `run-pass`, `compile-flags: -C no-prepopulate-passes -Cpasses=name-anon-globals`. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
Closure tests are sensitive to capture precision, last-use analysis, auto-trait derivation, and the selected call trait.

## Test/Build Signals
The strongest signal is `run-pass`: the program must compile and execute successfully under compiletest. Compile flags from directives are `compile-flags: -C no-prepopulate-passes -Cpasses=name-anon-globals`.
