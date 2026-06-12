# Research: sources/rust/tests/ui/methods/shadowed-intrinsic-method-deref.rs

## Purpose
- This UI test exercises Rust method lookup, receiver adjustment, and call resolution for a focused language edge case.
- Source comments emphasize: Type annotations just for clarity
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`.
- Structs: `S`.
- Traits: `bound`.
- Type aliases: `SCell`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Imports include `std::rc::Rc`, `std::cell::RefCell`, `std::borrow::Borrow`.
- Standard/core library touchpoints include `Rc`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- Compiletest directives present in the file define its harness mode: `//@ run-rustfix`.
- Inline annotations expect diagnostics including `ERROR : the trait bound `Rc<RefCell<S>>: Borrow<S>` is not satisfied...`, `NOTE : the trait `Borrow<S>` is not implemented for `Rc<RefCell<S>>``, `NOTE : there's an inherent method on `RefCell<S>` of the same name`.
