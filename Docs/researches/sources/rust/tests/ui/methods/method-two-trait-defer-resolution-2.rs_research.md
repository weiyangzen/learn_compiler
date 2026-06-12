# Research: sources/rust/tests/ui/methods/method-two-trait-defer-resolution-2.rs

## Purpose
- This test covers trait-driven method resolution with bounds, projections, object receivers, or alias-like self types.
- Source comments emphasize: Test that when we write `x.foo()`, we do not have to know the complete type of `x` in order to type-check the method call. In this case, we know that `x: Vec<_1>`, but we don't know what type
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `foo`, `call_foo_copy`, `call_foo_other`, `main`.
- Traits: `Foo`, `MyCopy`.
- Type aliases: `of`.
- Impl blocks under test: `impl get // chosen later. trait Foo`, `impl MyCopy for i32`, `impl Foo for Vec<T>`, `impl Foo for Vec<Box<i32>>`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Standard/core library touchpoints include `Box`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Inline annotations expect diagnostics including `WARN method `foo` is never used`.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
