# Research: sources/rust/tests/ui/traits/negative-impls/auxiliary/foreign_trait.rs
## Purpose
This Rust UI test exercises negative impl coherence in `sources/rust/tests/ui/traits/negative-impls/auxiliary/foreign_trait.rs`. Its expected harness mode is auxiliary crate, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `negative_impls`, `with_negative_coherence`.

## Important APIs/Data Structures
- Line 4: `trait ForeignTrait`.
- Line 6: `impl ForeignTrait for u32`.
- Line 7: `impl !ForeignTrait for String`.
- Feature gates under test: `negative_impls`, `with_negative_coherence`.

## Control Flow
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- This is an auxiliary crate intended to be built by another UI test via `aux-build`, so its public items are integration surface for companion fixtures.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Downstream fixtures may rely on these public definitions, so changing names or signatures can break tests outside this single file.

## Test/Build Signals
- Inferred test mode: `auxiliary crate`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
