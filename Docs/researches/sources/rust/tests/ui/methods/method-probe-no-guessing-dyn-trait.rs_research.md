# Research: sources/rust/tests/ui/methods/method-probe-no-guessing-dyn-trait.rs

## Purpose
- This test stresses method probing so candidate search reports the intended error without infinite recursion or unnecessary work.
- Source comments emphasize: Check that method matching does not make "guesses" depending on Deref impls that don't eventually end up being picked. An impl with less derefs will get called over an impl with more derefs,

## Important APIs/Data Structures
- Functions: `my_fn`, `deref`, `my_fn2`, `main`.
- Structs: `Foo`, `Bar`.
- Traits: `MyTrait1`, `MyTrait2`.
- Type aliases: `Target`.
- Impl blocks under test: `impl with less derefs will get called over an impl with more derefs...`, `impl MyTrait1 for Foo<u32>`, `impl Deref for Foo<()>`, `impl with less derefs, the "guess" will be // forced, so `(t: Bar<_...`, `impl MyTrait2 for u32`, `impl Deref for Bar<u8>`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Imports include `std::ops::Deref`.
- Standard/core library touchpoints include `Option`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
