# Research: sources/rust/tests/ui/coercion/structural_identity_dependent_reborrows.rs

## Purpose
This source is a focused Rust UI regression for type coercion, unsizing, reborrow, and least-upper-bound behavior. It targets structural identity dependent reborrows, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `foo`, `bar`, `expected`, `main`. Impl blocks cover `Fn()`. Compiler-facing constructs include `reborrow coercions`, `function item or pointer coercions`. It contains about 2 closure expression(s), which are the main behavioral data structures for capture and call-trait inference.

## Control Flow
The test enters through `main`; then builds closure values, applies expected type or trait obligations, and then calls or stores them to force inference; then lets expression typing attempt coercions at argument, return, assignment, array, or LUB sites; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for type coercion, unsizing, reborrow, and least-upper-bound behavior. Compiletest directives steer the harness with `edition: 2024`. Coercion integration points include expected-type propagation, autoderef/autoref, unsizing, trait object normalization, and LUB computation.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Closure tests are sensitive to capture precision, last-use analysis, auto-trait derivation, and the selected call trait. Coercion behavior is affected by expected-type propagation order and may change when inference fallback or trait object rules change.

## Test/Build Signals
Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s).
