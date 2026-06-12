# Research: sources/rust/tests/ui/methods/method-where-clause.rs

## Purpose
- This test covers trait-driven method resolution with bounds, projections, object receivers, or alias-like self types.
- Source comments emphasize: Test that we can use method notation to call methods based on a where clause type, and not only type parameters.

## Important APIs/Data Structures
- Functions: `foo`, `check`, `main`.
- Traits: `Foo`.
- Type aliases: `parameters`.
- Impl blocks under test: `impl Foo for Option<i32>`, `impl Foo for Option<u32>`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Standard/core library touchpoints include `Option`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
