# Research: sources/rust/tests/ui/traits/const-traits/staged-api.rs
## Purpose
This Rust UI test exercises const trait semantics in `sources/rust/tests/ui/traits/const-traits/staged-api.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `unstable`, `local_feature`, `const_trait_impl`, `staged_api`, `rustc_attrs`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: ! Checks whether we are properly enforcing recursive const stability for trait calls.

## Important APIs/Data Structures
- Line 1: `const stability`.
- Line 1: `trait calls`.
- Line 17: `struct Foo`.
- Line 21: `const MyTrait`.
- Line 22: `fn func`.
- Line 26: `const fn`.
- Line 30: `const contexts`.
- Line 31: `fn non_const_context`.
- Line 37: `const fn`.
- Line 53: `const fn`.
- Line 62: `const fn`.
- Line 75: `const fn`.
- Line 88: `const stability`.
- Line 90: `const trait`.
- Line 93: `const trait`.
- Line 96: `const U`.
- Line 97: `const stability`.
- Line 100: `const U`.
- 11 additional named declarations are present in the source.
- Line 21: `impl const MyTrait for Foo`.
- Line 96: `impl const U for u8`.
- Line 100: `impl const U for u16`.
- Line 105: `impl const U for u32`.
- Line 108: `impl const S for u8`.
- Line 111: `impl const S for u16`.
- Line 115: `impl const S for u32`.
- Line 22: associated or free item `func`.
- Line 26: associated or free item `conditionally_const`.
- Line 31: associated or free item `non_const_context`.
- Line 37: associated or free item `const_context`.
- Line 62: associated or free item `stable_const_context`.
- Line 75: associated or free item `implicitly_stable_const_context`.
- Line 90: associated or free item `trait`.
- Line 93: associated or free item `trait`.
- Line 118: associated or free item `main`.
- Feature gates under test: `unstable`, `local_feature`, `const_trait_impl`, `staged_api`, `rustc_attrs`.

## Control Flow
- Execution or type checking enters `main` at line 118, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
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
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@ compile-flags: -Znext-solver`.
- Harness directive: `//@ aux-build: staged-api.rs`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 24 total.
- Diagnostic sample: `Line 39: cannot use `#[feature(const_trait_impl)]``.
- Diagnostic sample: `Line 40: cannot use `#[feature(unstable)]``.
- Diagnostic sample: `Line 42: cannot use `#[feature(const_trait_impl)]``.
- Diagnostic sample: `Line 43: cannot use `#[feature(unstable)]``.
- Diagnostic sample: `Line 45: cannot use `#[feature(const_trait_impl)]``.
- Diagnostic sample: `Line 46: cannot use `#[feature(unstable)]``.
- Diagnostic sample: `Line 48: cannot use `#[feature(const_trait_impl)]``.
- Diagnostic sample: `Line 64: cannot use `#[feature(const_trait_impl)]``.
