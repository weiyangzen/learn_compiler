# Research: sources/rust/tests/ui/methods/trait-method-resolution-over-inherent-22684.rs

## Purpose
- This test covers trait-driven method resolution with bounds, projections, object receivers, or alias-like self types.
- Source comments emphasize: https://github.com/rust-lang/rust/issues/22684 Check that `bar` resolves to the trait method, not the inherent impl method.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `bar`, `main`.
- Structs: `Foo`.
- Traits: `Baz`, `method`.
- Impl blocks under test: `impl Foo`, `impl Baz for Foo`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Imports include `foo::Baz`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR mismatched types`.
