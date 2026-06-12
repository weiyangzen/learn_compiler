# Research: sources/rust/tests/ui/traits/default-method/rustc_must_implement_one_of_duplicates.rs
## Purpose
This Rust UI test exercises default trait methods in `sources/rust/tests/ui/traits/default-method/rustc_must_implement_one_of_duplicates.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `rustc_attrs`. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 5: `trait Trait`.
- Line 6: `fn a`.
- Line 13: `trait Trait1`.
- Line 14: `fn a`.
- Line 15: `fn b`.
- Line 16: `fn c`.
- Line 19: `fn main`.
- Line 6: associated or free item `a`.
- Line 14: associated or free item `a`.
- Line 15: associated or free item `b`.
- Line 16: associated or free item `c`.
- Line 19: associated or free item `main`.
- Feature gates under test: `rustc_attrs`.

## Control Flow
- Execution or type checking enters `main` at line 19, where the fixture instantiates the relevant obligations.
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
- Expected diagnostic annotations: 4 total.
- Diagnostic sample: `Line 4: functions names are duplicated`.
- Diagnostic sample: `Line 10: functions names are duplicated`.
- Diagnostic sample: `Line 11: functions names are duplicated`.
- Diagnostic sample: `Line 12: functions names are duplicated`.
