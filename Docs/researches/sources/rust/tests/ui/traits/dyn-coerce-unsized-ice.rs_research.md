# Research: sources/rust/tests/ui/traits/dyn-coerce-unsized-ice.rs
## Purpose
This Rust UI test exercises dyn trait/object behavior, regression coverage in `sources/rust/tests/ui/traits/dyn-coerce-unsized-ice.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `coerce_unsized`, `unsized_fn_params`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Regression test for:

## Important APIs/Data Structures
- Line 8: `trait Trait`.
- Line 10: `fn foo`.
- Line 10: `const dyn`.
- Line 16: `fn main`.
- Line 16: associated or free item `main`.
- Feature gates under test: `coerce_unsized`, `unsized_fn_params`.

## Control Flow
- Execution or type checking enters `main` at line 16, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `std::ops::CoerceUnsized` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.
- Object-safety and dyn coercion tests can be affected by vtable layout, unsizing, and receiver adjustment changes.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 2 total.
- Diagnostic sample: `Line 11: : the trait `CoerceUnsized` is not dyn compatible [E0038]`.
- Diagnostic sample: `Line 13: : the size for values of type `(dyn CoerceUnsized<*const (dyn Trait + 'static)> + 'static)` cannot be known at compilation time [E...`.
