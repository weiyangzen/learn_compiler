# Research: sources/rust/tests/ui/self/arbitrary-self-from-method-substs.rs
## Purpose
This listed file exercises arbitrary self type receiver typing, method lookup, and diagnostics for `arbitrary-self-from-method-substs`. Source comments summarize the scenario as: [default]~^ ERROR: `<FR as FindReceiver>::Receiver` cannot be used as the type of `self`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- struct `Foo`
- impl block
- struct `SmartPtr`
- struct `SmartPtr2`
- struct `Bar`
- trait `FindReceiver`
- struct `Silly`
- impl block
- fn `main`
- Attributes present: `#![cfg_attr(feature, feature(arbitrary_self_types))]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `std::ops::Deref`, `std::marker::PhantomData`.

## Integration Points
- Revision-specific annotations mean the test is run in multiple compiletest configurations with different expected diagnostics.

## Risks
- Arbitrary-self-type tests are sensitive to receiver candidate ordering, deref search, and diagnostic wording.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `revisions: default feature`.
- Inline diagnostic expectation markers: 10.
- Crate/item attributes influencing the build: `#![cfg_attr(feature, feature(arbitrary_self_types))]`.
- Platform/configuration tokens seen in source: `cfg_attr(feature, feature(arbitrary_self_types)`.
- Source size: 110 line(s), 3241 byte(s), from the listed file only.
