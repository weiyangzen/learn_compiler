# Research: sources/rust/tests/ui/traits/inherited-copy-bound.rs
## Purpose
This Rust UI test exercises Copy trait obligations in `sources/rust/tests/ui/traits/inherited-copy-bound.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Test that Copy bounds inherited by trait are checked.

## Important APIs/Data Structures
- Line 1: `trait are`.
- Line 5: `trait Foo`.
- Line 6: `fn foo`.
- Line 11: `fn take_param`.
- Line 13: `fn a`.
- Line 18: `fn b`.
- Line 25: `fn main`.
- Line 9: `impl <T: Copy> Foo for T`.
- Line 6: associated or free item `foo`.
- Line 11: associated or free item `take_param`.
- Line 13: associated or free item `a`.
- Line 18: associated or free item `b`.
- Line 25: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 25, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `std::any::Any` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 2 total.
- Diagnostic sample: `Line 15: E0277`.
- Diagnostic sample: `Line 22: E0038`.
