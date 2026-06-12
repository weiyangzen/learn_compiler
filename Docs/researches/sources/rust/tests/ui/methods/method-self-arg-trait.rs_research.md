# Research: sources/rust/tests/ui/methods/method-self-arg-trait.rs

## Purpose
- This test focuses on receiver forms and self-argument lowering for inherent or trait methods.
- Source comments emphasize: Test method calls with self as an argument FIXME(static_mut_refs): Do not allow `static_mut_refs` lint Test internal call.

## Important APIs/Data Structures
- Functions: `foo1`, `foo2`, `foo3`, `bar1`, `bar2`, `bar3`, `baz`, `main`.
- Structs: `Foo`.
- Traits: `Bar`.
- Impl blocks under test: `impl Bar for Foo`, `impl Foo`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- Unsafe blocks intentionally reach raw pointer, transmute, custom MIR, or packed-field behavior that safe Rust would reject or avoid.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Standard/core library touchpoints include `Box`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.
- The source intentionally uses unsafe or synthetic constructs; it should not be generalized as ordinary safe-code guidance.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
