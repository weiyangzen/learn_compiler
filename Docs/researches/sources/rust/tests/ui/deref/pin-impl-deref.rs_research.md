# Research: sources/rust/tests/ui/deref/pin-impl-deref.rs

## Purpose
This UI test checks dereference, deref coercion, or `Deref`/`DerefMut` semantics for `pin-impl-deref`. It
focuses on method lookup, loop desugaring, trait objects, pinning, callable dyn traits, slices, fn type
targets, or diagnostics for invalid dereferences. Source comments add this intent: The purpose of this file is
to track the error messages from Pin and DerefMut interacting.

## Important APIs/Data Structures
- declared items: struct MyUnpinType (line 8), impl MyUnpinType (line 10), fn at_self (line 11), fn at_mut_self (line 12), struct MyPinType (line 15), impl MyPinType (line 17), fn at_self (line 18), fn at_mut_self (line 19), fn impl_deref_mut (line 22), fn unpin_impl_ref (line 23), fn unpin_impl_mut (line 27), fn pin_impl_ref (line 30); 2 more declarations

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 4
diagnostic markers, with 4 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- imports: `use std::ops::DerefMut`; `use std::pin::Pin`

## Integration Points
- Integrated as a rustc UI test in the `deref` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to autoderef/autoref, method probe, coercion, trait object, and pin-related type checking paths.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.

## Test/Build Signals
- directives: `//@ check-fail`
- harness expectation: `compile-fail`
- expected diagnostics: 4 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 40 lines
