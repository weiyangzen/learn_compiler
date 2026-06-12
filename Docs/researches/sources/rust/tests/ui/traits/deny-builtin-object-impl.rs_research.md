# Research: sources/rust/tests/ui/traits/deny-builtin-object-impl.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/deny-builtin-object-impl.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `rustc_attrs`. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 8: `trait NotImplYesObject`.
- Line 12: `trait NotImplNotObject`.
- Line 15: `trait YesImplNotObject`.
- Line 18: `trait YesImplNotObject2`.
- Line 21: `trait are`.
- Line 26: `fn test_not_impl_yes_object`.
- Line 28: `fn test_not_impl_not_object`.
- Line 30: `fn test_yes_impl_not_object`.
- Line 32: `fn test_yes_impl_not_object2`.
- Line 34: `fn main`.
- Line 20: `impl NotImplYesObject for ()`.
- Line 23: `impl YesImplNotObject2 for dyn YesImplNotObject2`.
- Line 26: associated or free item `test_not_impl_yes_object`.
- Line 28: associated or free item `test_not_impl_not_object`.
- Line 30: associated or free item `test_yes_impl_not_object`.
- Line 32: associated or free item `test_yes_impl_not_object2`.
- Line 34: associated or free item `main`.
- Feature gates under test: `rustc_attrs`.

## Control Flow
- Execution or type checking enters `main` at line 34, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Revision directive `//@ revisions: current next` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.
- Object-safety and dyn coercion tests can be affected by vtable layout, unsizing, and receiver adjustment changes.

## Test/Build Signals
- Harness directive: `//@ revisions: current next`.
- Harness directive: `//@ ignore-compare-mode-next-solver (explicit revisions)`.
- Harness directive: `//@[next] compile-flags: -Znext-solver`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 5 total.
- Diagnostic sample: `Line 21: explicit impls for the `NotImplYesObject` trait are not permitted`.
- Diagnostic sample: `Line 24: the trait `YesImplNotObject2` is not dyn compatible`.
- Diagnostic sample: `Line 38: the trait `NotImplNotObject` is not dyn compatible`.
- Diagnostic sample: `Line 41: the trait `YesImplNotObject` is not dyn compatible`.
- Diagnostic sample: `Line 44: the trait `YesImplNotObject2` is not dyn compatible`.
