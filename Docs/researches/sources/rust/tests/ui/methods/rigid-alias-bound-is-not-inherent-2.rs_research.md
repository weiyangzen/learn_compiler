# Research: sources/rust/tests/ui/methods/rigid-alias-bound-is-not-inherent-2.rs

## Purpose
- This test covers trait-driven method resolution with bounds, projections, object receivers, or alias-like self types.
- Source comments emphasize: Regression test for <github.com/rust-lang/rust/issues/145185>. Note that we do not import Trait
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `method`, `foo`, `main`.
- Traits: `Trait`.
- Type aliases: `parameter`.
- Impl blocks under test: `impl Deref<Target: module::Trait>)`.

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
- The edition directive fixes parsing and lowering to edition `2015`.
- Inline annotations expect diagnostics including `ERROR no method named `method` found for type parameter`.
