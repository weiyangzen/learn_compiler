# Research: sources/rust/tests/ui/traits/inductive-overflow/supertrait-auto-trait.rs
## Purpose
This Rust UI test exercises overflow handling in `sources/rust/tests/ui/traits/inductive-overflow/supertrait-auto-trait.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `auto_traits`, `negative_impls`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Auto-trait-based version of #29859, supertrait version. Test that using

## Important APIs/Data Structures
- Line 8: `trait Magic`.
- Line 10: `fn copy`.
- Line 13: `struct NoClone`.
- Line 15: `fn main`.
- Line 10: associated or free item `copy`.
- Line 15: associated or free item `main`.
- Feature gates under test: `auto_traits`, `negative_impls`.

## Control Flow
- Execution or type checking enters `main` at line 15, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 8: E0568`.
