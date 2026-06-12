# Research: sources/rust/tests/ui/methods/method-trait-object-with-hrtb.rs

## Purpose
- This test covers trait-driven method resolution with bounds, projections, object receivers, or alias-like self types.
- Source comments emphasize: Check that method probing ObjectCandidate works in the presence of auto traits and/or HRTBs.

## Important APIs/Data Structures
- Functions: `foo`, `t1`, `t2`, `t3`, `t4`, `main`.
- Traits: `MyObject`.
- Type aliases: `Output`.
- Impl blocks under test: `impl MyObject<'a> for ()`.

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
- `//@ build-pass` means successful compilation is the signal; runtime execution is not required.
- `//@ check-pass` means type checking and analysis must succeed without full code generation expectations.
