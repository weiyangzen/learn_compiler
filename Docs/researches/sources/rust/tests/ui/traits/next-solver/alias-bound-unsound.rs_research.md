# Research: sources/rust/tests/ui/traits/next-solver/alias-bound-unsound.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/alias-bound-unsound.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `trivial_bounds`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Makes sure that alias bounds are not unsound!

## Important APIs/Data Structures
- Line 11: `trait Foo`.
- Line 12: `type Item`.
- Line 16: `fn copy_me`.
- Line 22: `type Item`.
- Line 26: `fn main`.
- Line 21: `impl Foo for ()`.
- Line 12: associated or free item `Item`.
- Line 16: associated or free item `copy_me`.
- Line 22: associated or free item `Item`.
- Line 26: associated or free item `main`.
- Feature gates under test: `trivial_bounds`.

## Control Flow
- Execution or type checking enters `main` at line 26, where the fixture instantiates the relevant obligations.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `std::convert::identity` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Targets the next trait solver integration path and often relies on `-Znext-solver` or revision-specific compile flags.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.
- Solver ambiguity, cycle caching, and canonical response behavior are sensitive to small changes in trait selection internals.

## Test/Build Signals
- Harness directive: `//@ compile-flags: -Znext-solver`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 5 total.
- Diagnostic sample: `Line 23: overflow evaluating the requirement `String: Copy``.
- Diagnostic sample: `Line 29: : overflow evaluating the requirement `<() as Foo>::Item == String` [E0275]`.
- Diagnostic sample: `Line 30: : overflow evaluating the requirement `<() as Foo>::Item == _` [E0275]`.
- Diagnostic sample: `Line 31: : overflow evaluating the requirement `<() as Foo>::Item == _` [E0275]`.
- Diagnostic sample: `Line 32: : overflow evaluating the requirement `<() as Foo>::Item == _` [E0275]`.
