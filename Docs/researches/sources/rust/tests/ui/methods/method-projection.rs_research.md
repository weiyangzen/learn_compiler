# Research: sources/rust/tests/ui/methods/method-projection.rs

## Purpose
- This test covers trait-driven method resolution with bounds, projections, object receivers, or alias-like self types.
- Source comments emphasize: Test that we can use method notation to call methods based on a projection bound from a trait. Issue #20469.

## Important APIs/Data Structures
- Functions: `make_string`, `get`, `foo`, `main`.
- Structs: `SomeStruct`, `SomeOtherStruct`.
- Traits: `MakeString`, `Foo`.
- Type aliases: `F`.
- Impl blocks under test: `impl MakeString for isize`, `impl MakeString for usize`, `impl Foo for SomeStruct`, `impl Foo for SomeOtherStruct`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Standard/core library touchpoints include `String`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
