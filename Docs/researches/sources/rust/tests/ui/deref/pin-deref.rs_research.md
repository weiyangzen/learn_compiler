# Research: sources/rust/tests/ui/deref/pin-deref.rs

## Purpose
This UI test checks dereference, deref coercion, or `Deref`/`DerefMut` semantics for `pin-deref`. It focuses
on method lookup, loop desugaring, trait objects, pinning, callable dyn traits, slices, fn type targets, or
diagnostics for invalid dereferences. Source comments add this intent: The purpose of this file is to track
the error messages from Pin and DerefMut interacting. Identical to `pin-deref-const.rs` except for being
stable and not using `const fn`.

## Important APIs/Data Structures
- declared items: struct MyUnpinType (line 10), impl MyUnpinType (line 12), fn at_self (line 13), fn at_mut_self (line 14), struct MyPinType (line 17), impl MyPinType (line 19), fn at_self (line 20), fn at_mut_self (line 21), fn call_mut_ref_unpin (line 24), fn call_ref_unpin (line 29), fn call_mut_ref_pin (line 34), fn call_ref_pin (line 39); 9 more declarations

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 6
diagnostic markers, with 6 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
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
- expected diagnostics: 6 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 76 lines
