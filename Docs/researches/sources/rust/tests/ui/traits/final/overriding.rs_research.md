# Research: sources/rust/tests/ui/traits/final/overriding.rs
## Purpose
This Rust UI test exercises final trait item experiments in `sources/rust/tests/ui/traits/final/overriding.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `final_associated_functions`. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 3: `trait Foo`.
- Line 4: `fn method`.
- Line 8: `fn method`.
- Line 12: `fn main`.
- Line 7: `impl Foo for ()`.
- Line 8: associated or free item `method`.
- Line 12: associated or free item `main`.
- Feature gates under test: `final_associated_functions`.

## Control Flow
- Execution or type checking enters `main` at line 12, where the fixture instantiates the relevant obligations.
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
- Diagnostic sample: `Line 9: cannot override `method` because it already has a `final` definition in the trait`.
