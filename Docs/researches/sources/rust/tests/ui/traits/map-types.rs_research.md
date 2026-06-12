# Research: sources/rust/tests/ui/traits/map-types.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/map-types.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Test that trait types printed in error msgs include the type arguments.

## Important APIs/Data Structures
- Line 5: `trait Map`.
- Line 7: `fn get`.
- Line 12: `trait types`.
- Line 12: `type arguments`.
- Line 14: `fn main`.
- Line 10: `impl <K, V> Map<K, V> for HashMap<K, V>`.
- Line 7: associated or free item `get`.
- Line 14: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 14, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `std::collections::HashMap` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 18: `Box<dyn Map<isize, isize>>: Map<usize, isize>` is not satisfied`.
