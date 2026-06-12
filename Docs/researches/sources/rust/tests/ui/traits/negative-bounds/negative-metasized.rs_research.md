# Research: sources/rust/tests/ui/traits/negative-bounds/negative-metasized.rs
## Purpose
This Rust UI test exercises negative bound diagnostics in `sources/rust/tests/ui/traits/negative-bounds/negative-metasized.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `negative_bounds`, `sized_hierarchy`. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 9: `fn foo`.
- Line 11: `fn bar`.
- Line 13: `trait bound`.
- Line 16: `fn main`.
- Line 18: `trait bound`.
- Line 20: `trait bound`.
- Line 9: associated or free item `foo`.
- Line 11: associated or free item `bar`.
- Line 16: associated or free item `main`.
- Feature gates under test: `negative_bounds`, `sized_hierarchy`.

## Control Flow
- Execution or type checking enters `main` at line 16, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `std::marker::MetaSized` into the test namespace.
- Revision directive `//@ revisions: current next` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@ revisions: current next`.
- Harness directive: `//@ ignore-compare-mode-next-solver (explicit revisions)`.
- Harness directive: `//@[next] compile-flags: -Znext-solver`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 3 total.
- Diagnostic sample: `Line 13: the trait bound `T: !MetaSized` is not satisfied`.
- Diagnostic sample: `Line 18: the trait bound `(): !MetaSized` is not satisfied`.
- Diagnostic sample: `Line 20: the trait bound `str: !MetaSized` is not satisfied`.
