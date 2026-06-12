# Research: sources/rust/tests/ui/methods/method-two-trait-defer-resolution-1.rs

## Purpose
- This test covers trait-driven method resolution with bounds, projections, object receivers, or alias-like self types.
- Source comments emphasize: Test that we pick which version of `foo` to run based on the type that is (ultimately) inferred for `x`.

## Important APIs/Data Structures
- Functions: `foo`, `call_foo_uint`, `call_foo_int`, `main`.
- Traits: `foo`.
- Type aliases: `that`.
- Impl blocks under test: `impl foo for Vec<u32>`, `impl foo for Vec<i32>`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
