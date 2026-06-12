# Research: sources/rust/tests/ui/methods/method-recursive-blanket-impl.rs

## Purpose
- This UI test exercises Rust method lookup, receiver adjustment, and call resolution for a focused language edge case.
- Source comments emphasize: Test that we don't trigger on the blanket impl for all `&'a T` but rather keep autoderefing and trigger on the underlying impl. To know not to stop at the blanket, we have to recursively evaluate
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `foo`, `main`.
- Structs: `MyType`.
- Traits: `Foo`, `Bar`.
- Impl blocks under test: `impl Foo<u8> for [u8]`, `impl Foo<A> for &'a T where T: Foo<A>`, `impl Bar for MyType`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Imports include `std::marker::Sized`.
- Standard/core library touchpoints include `std::marker`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Inline annotations expect diagnostics including `WARN trait `Foo` is never used`.
