# Research: sources/rust/tests/ui/traits/default_auto_traits/default-bounds.rs
## Purpose
This Rust UI test exercises default auto trait bounds in `sources/rust/tests/ui/traits/default_auto_traits/default-bounds.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `auto_traits`, `lang_items`, `negative_impls`, `no_core`, `rustc_attrs`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: checking that bounds can be added explicitly

## Important APIs/Data Structures
- Line 15: `trait PointeeSized`.
- Line 18: `trait MetaSized`.
- Line 21: `trait Sized`.
- Line 24: `trait Copy`.
- Line 27: `trait Leak`.
- Line 30: `trait SyncDrop`.
- Line 32: `struct Forbidden`.
- Line 37: `struct Accepted`.
- Line 39: `fn bar`.
- Line 41: `fn main`.
- Line 44: `trait bound`.
- Line 45: `trait bound`.
- Line 34: `impl !Leak for Forbidden`.
- Line 35: `impl !SyncDrop for Forbidden`.
- Line 39: associated or free item `bar`.
- Line 41: associated or free item `main`.
- Feature gates under test: `auto_traits`, `lang_items`, `negative_impls`, `no_core`, `rustc_attrs`.

## Control Flow
- Execution or type checking enters `main` at line 41, where the fixture instantiates the relevant obligations.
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
- Harness directive: `//@ compile-flags: -Zexperimental-default-bounds`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 2 total.
- Diagnostic sample: `Line 44: the trait bound `Forbidden: Leak` is not satisfied`.
- Diagnostic sample: `Line 45: the trait bound `Forbidden: SyncDrop` is not satisfied`.
