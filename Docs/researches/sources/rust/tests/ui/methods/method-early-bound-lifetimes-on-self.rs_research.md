# Research: sources/rust/tests/ui/methods/method-early-bound-lifetimes-on-self.rs

## Purpose
- This UI test exercises Rust method lookup, receiver adjustment, and call resolution for a focused language edge case.
- Source comments emphasize: Check that we successfully handle methods where the `self` type has an early-bound lifetime. Issue #18208.

## Important APIs/Data Structures
- Functions: `init_cursor`, `main`.
- Structs: `Cursor`, `SimpleNavigator`.
- Traits: `CursorNavigator`.
- Type aliases: `has`.
- Impl blocks under test: `impl CursorNavigator for SimpleNavigator`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Imports include `std::marker`.
- Standard/core library touchpoints include `std::marker`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.
- Early-bound and late-bound lifetime classification is fragile because the same syntax is accepted in some UFCS or method-call positions and rejected in others.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
