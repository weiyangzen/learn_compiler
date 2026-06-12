# Research: sources/rust/tests/ui/traits/negative-bounds/opaque-type-unsatisfied-bound.rs
## Purpose
This Rust UI test exercises negative bound diagnostics in `sources/rust/tests/ui/traits/negative-bounds/opaque-type-unsatisfied-bound.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `negative_bounds`, `negative_impls`. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 5: `trait Trait`.
- Line 8: `fn produce`.
- Line 9: `fn consume`.
- Line 11: `fn main`.
- Line 12: `trait bound`.
- Line 15: `fn weird0`.
- Line 16: `trait bound`.
- Line 17: `fn weird1`.
- Line 18: `trait bound`.
- Line 19: `fn weird2`.
- Line 20: `trait bound`.
- Line 6: `impl !Trait for ()`.
- Line 8: associated or free item `produce`.
- Line 9: associated or free item `consume`.
- Line 11: associated or free item `main`.
- Line 15: associated or free item `weird0`.
- Line 17: associated or free item `weird1`.
- Line 19: associated or free item `weird2`.
- Feature gates under test: `negative_bounds`, `negative_impls`.

## Control Flow
- Execution or type checking enters `main` at line 11, where the fixture instantiates the relevant obligations.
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
- Harness directive: `//@ compile-flags: -Znext-solver`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 5 total.
- Diagnostic sample: `Line 12: the trait bound `impl !Trait: Trait` is not satisfied`.
- Diagnostic sample: `Line 16: the trait bound `(): !Sized` is not satisfied`.
- Diagnostic sample: `Line 18: the trait bound `(): !Sized` is not satisfied`.
- Diagnostic sample: `Line 20: the trait bound `(): !Sized` is not satisfied`.
- Diagnostic sample: `Line 21: the size for values of type`.
