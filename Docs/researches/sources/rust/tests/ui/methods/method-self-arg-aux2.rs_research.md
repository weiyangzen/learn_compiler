# Research: sources/rust/tests/ui/methods/method-self-arg-aux2.rs

## Purpose
- This test focuses on receiver forms and self-argument lowering for inherent or trait methods.
- Source comments emphasize: Test method calls with self as an argument (cross-crate) Test external call.

## Important APIs/Data Structures
- Functions: `main`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Compiletest builds auxiliary crate(s): `method_self_arg2.rs`.
- External crates referenced in source: `method_self_arg2`.
- Imports include `method_self_arg2::{Foo, Bar}`.
- Standard/core library touchpoints include `Box`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.
- The `aux-build` directive connects this test to a sibling auxiliary file that must be compiled with compatible crate metadata.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Auxiliary crate dependencies are declared with `aux-build`: `method_self_arg2.rs`.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
