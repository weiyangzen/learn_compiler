# Research: sources/rust/tests/ui/methods/self-type-is-sup-no-eq.rs

## Purpose
- This UI test exercises Rust method lookup, receiver adjustment, and call resolution for a focused language edge case.
- Source comments emphasize: Test that we use `sup` not `eq` during method probe, since this has an effect on the leak check. This is (conceptually) minimized from a crater run for `wrend 0.3.6`.

## Important APIs/Data Structures
- Functions: `deref`, `method`, `main`.
- Structs: `A`, `B`.
- Type aliases: `Target`.
- Impl blocks under test: `impl Deref for A`, `impl B<dyn Fn(T)>`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Imports include `std::ops::Deref`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- `//@ check-pass` means type checking and analysis must succeed without full code generation expectations.
