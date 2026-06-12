# Research: sources/rust/tests/ui/traits/copy-bounds-impl-type-params.rs
## Purpose
This Rust UI test exercises Copy trait obligations in `sources/rust/tests/ui/traits/copy-bounds-impl-type-params.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Issue #14061: tests the interaction between generic implementation

## Important APIs/Data Structures
- Line 2: `trait objects`.
- Line 6: `struct S`.
- Line 8: `trait Gettable`.
- Line 9: `fn get`.
- Line 16: `fn f`.
- Line 23: `fn g`.
- Line 30: `fn foo`.
- Line 36: `fn foo2`.
- Line 42: `fn foo3`.
- Line 43: `struct Foo`.
- Line 50: `fn main`.
- Line 14: `impl <T: Send + Copy + 'static> Gettable<T> for S<T>`.
- Line 9: associated or free item `get`.
- Line 16: associated or free item `f`.
- Line 23: associated or free item `g`.
- Line 30: associated or free item `foo`.
- Line 36: associated or free item `foo2`.
- Line 42: associated or free item `foo3`.
- Line 50: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 50, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `std::marker` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.
- Object-safety and dyn coercion tests can be affected by vtable layout, unsizing, and receiver adjustment changes.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 7 total.
- Diagnostic sample: `Line 19: `T` cannot be sent between threads safely`.
- Diagnostic sample: `Line 20: : Copy` is not satisfied`.
- Diagnostic sample: `Line 26: `T` cannot be sent between threads safely`.
- Diagnostic sample: `Line 27: : Copy` is not satisfied`.
- Diagnostic sample: `Line 33: : lifetime may not live long enough`.
- Diagnostic sample: `Line 39: : Copy` is not satisfied`.
- Diagnostic sample: `Line 47: : Copy` is not satisfied`.
