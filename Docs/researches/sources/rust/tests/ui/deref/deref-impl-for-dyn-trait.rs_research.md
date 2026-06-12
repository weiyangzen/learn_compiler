# Research: sources/rust/tests/ui/deref/deref-impl-for-dyn-trait.rs

## Purpose
This UI test checks dereference, deref coercion, or `Deref`/`DerefMut` semantics for `deref-impl-for-dyn-
trait`. It focuses on method lookup, loop desugaring, trait objects, pinning, callable dyn traits, slices, fn
type targets, or diagnostics for invalid dereferences. Source comments add this intent: Regression test for
https://github.com/rust-lang/rust/issues/27697

## Important APIs/Data Structures
- declared items: trait MyTrait (line 7), fn do_something (line 8), fn as_str (line 9), impl Deref for dyn MyTrait (line 12), type Target (line 13), fn deref (line 14), fn trait_object_does_something (line 19), fn main (line 23)

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- imports: `use std::ops::Deref`

## Integration Points
- Integrated as a rustc UI test in the `deref` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to autoderef/autoref, method probe, coercion, trait object, and pin-related type checking paths.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.

## Test/Build Signals
- directives: `//@ check-pass`
- harness expectation: `check-pass`
- expected diagnostics: none inline in this source
- source size signal: 23 lines
