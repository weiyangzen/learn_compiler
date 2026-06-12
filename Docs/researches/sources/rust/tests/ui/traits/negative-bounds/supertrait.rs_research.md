# Research: sources/rust/tests/ui/traits/negative-bounds/supertrait.rs
## Purpose
This Rust UI test exercises negative bound diagnostics in `sources/rust/tests/ui/traits/negative-bounds/supertrait.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `negative_bounds`.

## Important APIs/Data Structures
- Line 5: `trait A`.
- Line 6: `trait B`.
- Line 8: `fn main`.
- Line 8: associated or free item `main`.
- Feature gates under test: `negative_bounds`.

## Control Flow
- Execution or type checking enters `main` at line 8, where the fixture instantiates the relevant obligations.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.

## Test/Build Signals
- Harness directive: `//@ check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
