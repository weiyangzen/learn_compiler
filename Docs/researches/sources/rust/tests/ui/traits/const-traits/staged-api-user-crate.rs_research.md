# Research: sources/rust/tests/ui/traits/const-traits/staged-api-user-crate.rs
## Purpose
This Rust UI test exercises const trait semantics in `sources/rust/tests/ui/traits/const-traits/staged-api-user-crate.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Const stability has no impact on usage in non-const contexts.

## Important APIs/Data Structures
- Line 6: `const contexts`.
- Line 7: `fn non_const_context`.
- Line 11: `const fn`.
- Line 13: `const associated`.
- Line 14: `const trait`.
- Line 17: `fn main`.
- Line 7: associated or free item `non_const_context`.
- Line 11: associated or free item `stable_const_context`.
- Line 17: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 17, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- External crate dependency: `staged_api`.
- Imports `staged_api::*` into the test namespace.
- UI harness auxiliary build directive `//@ aux-build: staged-api.rs` links another fixture crate.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Depends on one or more auxiliary fixtures and validates cross-crate trait behavior.
- Exercises unstable const trait plumbing that connects parsing, feature gating, trait selection, and const-eval eligibility.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@ aux-build: staged-api.rs`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 2 total.
- Diagnostic sample: `Line 13: cannot call conditionally-const associated function `<staged_api::Unstable as staged_api::MyTrait>::func` in constant functions`.
- Diagnostic sample: `Line 14: `staged_api::MyTrait` is not yet stable as a const trait`.
