# Research: sources/rust/tests/ui/on-unimplemented/feature-gate-on-unimplemented.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Test that `#[rustc_on_unimplemented]` is gated by `rustc_attrs` feature gate.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`.
- Traits: `Foo`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR use of an internal attribute [E0658]`, `NOTE the `#[rustc_on_unimplemented]` attribute is an internal imple...`, `NOTE see `#[diagnostic::on_unimplemented]` for the stable equivalen...`.
