# Research: sources/rust/tests/ui/deref/deref-newtype-method-call.rs

## Purpose
This UI test checks dereference, deref coercion, or `Deref`/`DerefMut` semantics for `deref-newtype-method-
call`. It focuses on method lookup, loop desugaring, trait objects, pinning, callable dyn traits, slices, fn
type targets, or diagnostics for invalid dereferences. Source comments add this intent: Regression test for
https://github.com/rust-lang/rust/issues/22992

## Important APIs/Data Structures
- declared items: struct A (line 4), struct B (line 5), impl Deref for A (line 9), type Target (line 10), fn deref (line 11), impl B (line 14), fn foo (line 15), fn main (line 18)

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Important function entry points include `deref`,
`foo`, `main`.

## Dependencies
- imports: `use std::ops::Deref`

## Integration Points
- Integrated as a rustc UI test in the `deref` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to autoderef/autoref, method probe, coercion, trait object, and pin-related type checking paths.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.

## Test/Build Signals
- directives: `//@ run-pass`
- harness expectation: `run-pass`
- expected diagnostics: none inline in this source
- source size signal: 20 lines
