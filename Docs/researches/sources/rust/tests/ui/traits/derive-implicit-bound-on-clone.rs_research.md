# Research: sources/rust/tests/ui/traits/derive-implicit-bound-on-clone.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/derive-implicit-bound-on-clone.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Issue #146515

## Important APIs/Data Structures
- Line 5: `struct ContainsRc`.
- Line 9: `fn clone_me`.
- Line 15: `struct ContainsRcSingle`.
- Line 19: `fn clone_me_single`.
- Line 24: `fn main`.
- Line 9: associated or free item `clone_me`.
- Line 19: associated or free item `clone_me_single`.
- Line 24: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 24, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `std::rc::Rc` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 6 total.
- Diagnostic sample: `Line 5: `Clone` is not implemented`.
- Diagnostic sample: `Line 10: E0308`.
- Diagnostic sample: `Line 11: consider manually implementing `Clone``.
- Diagnostic sample: `Line 15: `Clone` is not implemented`.
- Diagnostic sample: `Line 20: E0308`.
- Diagnostic sample: `Line 21: consider manually implementing `Clone``.
