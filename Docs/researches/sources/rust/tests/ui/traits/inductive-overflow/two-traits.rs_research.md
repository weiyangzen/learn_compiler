# Research: sources/rust/tests/ui/traits/inductive-overflow/two-traits.rs
## Purpose
This Rust UI test exercises overflow handling in `sources/rust/tests/ui/traits/inductive-overflow/two-traits.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Regression test for #29859, initial version. This example allowed

## Important APIs/Data Structures
- Line 2: `trait bounds`.
- Line 7: `trait Magic`.
- Line 8: `type X`.
- Line 11: `type X`.
- Line 15: `fn check`.
- Line 17: `fn wizard`.
- Line 19: `fn main`.
- Line 10: `impl <T: Magic> Magic for T`.
- Line 8: associated or free item `X`.
- Line 11: associated or free item `X`.
- Line 15: associated or free item `check`.
- Line 17: associated or free item `wizard`.
- Line 19: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 19, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `std::marker::{Sync as Trait}` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 2 total.
- Diagnostic sample: `Line 12: E0277`.
- Diagnostic sample: `Line 20: E0275`.
