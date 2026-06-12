# Research: sources/rust/tests/ui/closures/closure-clone-requires-captured-clone.rs

## Purpose
This source is a focused Rust UI regression for closure capture, call trait, inference, and diagnostic behavior. It targets closure clone requires captured clone, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Types/traits: `NonClone`. Compiler-facing constructs include `move closure captures`, `closure cloning requirements`, `closure parameter or body syntax`, `moves from captured upvars`. It contains about 1 closure expression(s), which are the main behavioral data structures for capture and call-trait inference.

## Control Flow
The test enters through `main`; then builds closure values, applies expected type or trait obligations, and then calls or stores them to force inference; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure capture, call trait, inference, and diagnostic behavior. Compiletest directives steer the harness with `edition:2015..2021`, `compile-flags: --diagnostic-width=300`. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Closure tests are sensitive to capture precision, last-use analysis, auto-trait derivation, and the selected call trait.

## Test/Build Signals
Compile flags from directives are `compile-flags: --diagnostic-width=300`. Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s).
