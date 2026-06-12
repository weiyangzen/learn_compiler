# Research: sources/rust/tests/ui/traits/const-traits/syntactical-unstable.rs
## Purpose
This Rust UI test exercises const trait semantics in `sources/rust/tests/ui/traits/const-traits/syntactical-unstable.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `const_trait_impl`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Ensure that we enforce const stability of traits in `[const]`/`const` bounds.

## Important APIs/Data Structures
- Line 3: `const stability`.
- Line 12: `const trait`.
- Line 13: `const library`.
- Line 14: `type Item`.
- Line 15: `const library`.
- Line 18: `const fn`.
- Line 19: `const library`.
- Line 21: `const fn`.
- Line 22: `const library`.
- Line 24: `const fn`.
- Line 25: `const library`.
- Line 27: `struct Local`.
- Line 28: `const MyTrait`.
- Line 29: `const library`.
- Line 30: `fn func`.
- Line 33: `fn main`.
- Line 28: `impl const MyTrait for Local`.
- Line 12: associated or free item `trait`.
- Line 14: associated or free item `Item`.
- Line 18: associated or free item `where_clause`.
- Line 21: associated or free item `nested`.
- Line 24: associated or free item `rpit`.
- Line 30: associated or free item `func`.
- Line 33: associated or free item `main`.
- Feature gates under test: `const_trait_impl`.

## Control Flow
- Execution or type checking enters `main` at line 33, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- External crate dependency: `staged_api`.
- Imports `std::ops::Deref` into the test namespace.
- Imports `staged_api::MyTrait` into the test namespace.
- UI harness auxiliary build directive `//@ aux-build:staged-api.rs` links another fixture crate.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Depends on one or more auxiliary fixtures and validates cross-crate trait behavior.
- Exercises unstable const trait plumbing that connects parsing, feature gating, trait selection, and const-eval eligibility.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@ aux-build:staged-api.rs`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 6 total.
- Diagnostic sample: `Line 13: use of unstable const library feature `unstable``.
- Diagnostic sample: `Line 15: use of unstable const library feature `unstable``.
- Diagnostic sample: `Line 19: use of unstable const library feature `unstable``.
- Diagnostic sample: `Line 22: use of unstable const library feature `unstable``.
- Diagnostic sample: `Line 25: use of unstable const library feature `unstable``.
- Diagnostic sample: `Line 29: use of unstable const library feature `unstable``.
