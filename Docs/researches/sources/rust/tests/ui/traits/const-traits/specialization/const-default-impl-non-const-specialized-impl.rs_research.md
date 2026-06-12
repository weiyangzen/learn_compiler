# Research: sources/rust/tests/ui/traits/const-traits/specialization/const-default-impl-non-const-specialized-impl.rs
## Purpose
This Rust UI test exercises const trait semantics, const-aware specialization in `sources/rust/tests/ui/traits/const-traits/specialization/const-default-impl-non-const-specialized-impl.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `const_trait_impl`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Tests that specializing trait impls must be at least as const as the default impl.

## Important APIs/Data Structures
- Line 1: `trait impls`.
- Line 1: `const as`.
- Line 8: `const trait`.
- Line 9: `fn value`.
- Line 12: `const Value`.
- Line 13: `fn value`.
- Line 18: `struct FortyTwo`.
- Line 22: `fn value`.
- Line 28: `fn main`.
- Line 12: `impl <T> const Value for T`.
- Line 20: `impl Value for FortyTwo`.
- Line 8: associated or free item `trait`.
- Line 9: associated or free item `value`.
- Line 13: associated or free item `value`.
- Line 22: associated or free item `value`.
- Line 28: associated or free item `main`.
- Feature gates under test: `const_trait_impl`.

## Control Flow
- Execution or type checking enters `main` at line 28, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Default impl/item declarations create a specialization lattice for the compiler to compare.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Revision directive `//@ revisions: spec min_spec` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.
- Exercises unstable const trait plumbing that connects parsing, feature gating, trait selection, and const-eval eligibility.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.
- Specialization ordering and constness interactions are fragile because overlap checks and default item inheritance must agree.

## Test/Build Signals
- Harness directive: `//@ revisions: spec min_spec`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 21: conflicting implementations`.
