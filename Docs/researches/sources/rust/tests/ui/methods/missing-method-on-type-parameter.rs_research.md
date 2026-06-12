# Research: sources/rust/tests/ui/methods/missing-method-on-type-parameter.rs

## Purpose
- This negative UI test verifies method-not-found diagnostics and suggestions for an unavailable receiver method.
- Source comments emphasize: Regression test for https://github.com/rust-lang/rust/issues/129205
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `x`, `main`.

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
- The edition directive fixes parsing and lowering to edition `2015..2021`.
- Inline annotations expect diagnostics including `ERROR E0599`.
