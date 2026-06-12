# Research: sources/rust/tests/ui/traits/negative-impls/rely-on-negative-impl-in-coherence.rs
## Purpose
This Rust UI test exercises negative impl coherence in `sources/rust/tests/ui/traits/negative-impls/rely-on-negative-impl-in-coherence.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `negative_impls`, `with_negative_coherence`. An in-file comment frames the scenario as: Test that we cannot implement `LocalTrait` for `String`,

## Important APIs/Data Structures
- Line 20: `trait LocalTrait`.
- Line 24: `fn main`.
- Line 21: `impl <T: ForeignTrait> LocalTrait for T`.
- Line 22: `impl LocalTrait for String`.
- Line 24: associated or free item `main`.
- Feature gates under test: `negative_impls`, `with_negative_coherence`.

## Control Flow
- Execution or type checking enters `main` at line 24, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- External crate dependency: `foreign_trait`.
- Imports `foreign_trait::ForeignTrait` into the test namespace.
- UI harness auxiliary build directive `//@ aux-build: foreign_trait.rs` links another fixture crate.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Depends on one or more auxiliary fixtures and validates cross-crate trait behavior.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.

## Test/Build Signals
- Harness directive: `//@ check-pass`.
- Harness directive: `//@ aux-build: foreign_trait.rs`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
