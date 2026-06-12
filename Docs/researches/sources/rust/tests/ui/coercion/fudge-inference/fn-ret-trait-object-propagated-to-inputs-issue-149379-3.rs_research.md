# Research: sources/rust/tests/ui/coercion/fudge-inference/fn-ret-trait-object-propagated-to-inputs-issue-149379-3.rs

## Purpose
This source is a focused Rust UI regression for type coercion, unsizing, reborrow, and least-upper-bound behavior. It targets fn ret trait object propagated to inputs issue regression for issue 3, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `field_to_box1`, `field_to_box2`, `field_to_box3`, `main`. Types/traits: `Foo`, `Bar`. Compiler-facing constructs include `dynamic trait objects`, `box/smart pointer coercions`, `function item or pointer coercions`.

## Control Flow
The test enters through `main`; then lets expression typing attempt coercions at argument, return, assignment, array, or LUB sites; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for type coercion, unsizing, reborrow, and least-upper-bound behavior. Compiletest directives steer the harness with `revisions: current next`, `ignore-compare-mode-next-solver (explicit revisions)`, `[next] compile-flags: -Znext-solver`. Coercion integration points include expected-type propagation, autoderef/autoref, unsizing, trait object normalization, and LUB computation.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Coercion behavior is affected by expected-type propagation order and may change when inference fallback or trait object rules change.

## Test/Build Signals
Compile flags from directives are `[next] compile-flags: -Znext-solver`. Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s).
