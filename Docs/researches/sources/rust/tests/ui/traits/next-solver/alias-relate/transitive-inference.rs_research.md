# Research: sources/rust/tests/ui/traits/next-solver/alias-relate/transitive-inference.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/alias-relate/transitive-inference.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: Regression test for trait-system-refactor-initiative#7. This test

## Important APIs/Data Structures
- Line 14: `struct Foo`.
- Line 16: `trait Trait`.
- Line 17: `type Assoc`.
- Line 19: `fn to_assoc`.
- Line 23: `type Assoc`.
- Line 24: `fn to_assoc`.
- Line 29: `type Assoc`.
- Line 30: `fn to_assoc`.
- Line 36: `fn main`.
- Line 22: `impl Trait for Foo<u32, i32>`.
- Line 28: `impl Trait for Foo<i32, u32>`.
- Line 17: associated or free item `Assoc`.
- Line 19: associated or free item `to_assoc`.
- Line 23: associated or free item `Assoc`.
- Line 24: associated or free item `to_assoc`.
- Line 29: associated or free item `Assoc`.
- Line 30: associated or free item `to_assoc`.
- Line 36: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 36, where the fixture instantiates the relevant obligations.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- Imports `std::marker::PhantomData` into the test namespace.
- Revision directive `//@ revisions: old next` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.
- Targets the next trait solver integration path and often relies on `-Znext-solver` or revision-specific compile flags.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Solver ambiguity, cycle caching, and canonical response behavior are sensitive to small changes in trait selection internals.

## Test/Build Signals
- Harness directive: `//@ revisions: old next`.
- Harness directive: `//@[next] compile-flags: -Znext-solver=globally`.
- Harness directive: `//@ ignore-compare-mode-next-solver (explicit revisions)`.
- Harness directive: `//@ check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
