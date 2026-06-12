# Research: sources/rust/tests/ui/traits/negative-impls/negative-specializes-negative.rs
## Purpose
This Rust UI test exercises negative impl coherence in `sources/rust/tests/ui/traits/negative-impls/negative-specializes-negative.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `specialization`, `negative_impls`. An in-file comment frames the scenario as: Test a negative impl that "specializes" another negative impl.

## Important APIs/Data Structures
- Line 8: `trait MyTrait`.
- Line 13: `fn main`.
- Line 10: `impl <T> !MyTrait for T`.
- Line 11: `impl !MyTrait for u32`.
- Line 13: associated or free item `main`.
- Feature gates under test: `specialization`, `negative_impls`.

## Control Flow
- Execution or type checking enters `main` at line 13, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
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
