# Research: sources/rust/tests/ui/deref/pin-deref-const.rs

## Purpose
This UI test checks dereference, deref coercion, or `Deref`/`DerefMut` semantics for `pin-deref-const`. It
focuses on method lookup, loop desugaring, trait objects, pinning, callable dyn traits, slices, fn type
targets, or diagnostics for invalid dereferences. Source comments add this intent: The purpose of this file is
to track the error messages from Pin and DerefMut interacting. Identical to `pin-deref.rs` except for using
unstable `const fn`.

## Important APIs/Data Structures
- feature gates: `const_convert`, `const_trait_impl`
- declared items: struct MyUnpinType (line 13), impl MyUnpinType (line 15), const fn (line 16), const fn (line 17), struct MyPinType (line 20), impl MyPinType (line 22), const fn (line 23), const fn (line 24), const fn (line 27), const fn (line 32), const fn (line 37), const fn (line 42); 9 more declarations

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 6
diagnostic markers, with 6 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `const_convert`, `const_trait_impl`
- imports: `use std::ops::DerefMut`; `use std::pin::Pin`

## Integration Points
- Integrated as a rustc UI test in the `deref` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to autoderef/autoref, method probe, coercion, trait object, and pin-related type checking paths.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.

## Test/Build Signals
- directives: `//@ check-fail`
- harness expectation: `compile-fail`
- expected diagnostics: 6 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 79 lines
