# Research: sources/rust/tests/ui/traits/next-solver/cycles/coinduction/incompleteness-unstable-result.rs
## Purpose
This Rust UI test exercises next trait solver, cycle handling in `sources/rust/tests/ui/traits/next-solver/cycles/coinduction/incompleteness-unstable-result.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `rustc_attrs`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: This test is incredibly subtle. At its core the goal is to get a coinductive cycle,

## Important APIs/Data Structures
- Line 21: `trait Trait`.
- Line 22: `struct A`.
- Line 22: `const T`.
- Line 23: `struct B`.
- Line 23: `const T`.
- Line 25: `trait IncompleteGuidance`.
- Line 30: `trait ImplGuidance`.
- Line 43: `trait ToU8`.
- Line 53: `fn impls_trait`.
- Line 55: `fn with_bound`.
- Line 67: `trait bound`.
- Line 70: `fn main`.
- Line 26: `impl <T, U: 'static> IncompleteGuidance<U, u8> for T`.
- Line 27: `impl <T, U: 'static> IncompleteGuidance<U, i8> for T`.
- Line 28: `impl <T, U: 'static> IncompleteGuidance<U, i16> for T`.
- Line 31: `impl <T> ImplGuidance<u32, u8> for T`.
- Line 32: `impl <T> ImplGuidance<i32, i8> for T`.
- Line 34: `impl <T, U, V, D> Trait<U, V, D> for A<T>`.
- Line 44: `impl ToU8<u8> for ()`.
- Line 46: `impl <T, U, V, D> Trait<U, V, D> for B<T>`.
- Line 53: associated or free item `impls_trait`.
- Line 55: associated or free item `with_bound`.
- Line 70: associated or free item `main`.
- Feature gates under test: `rustc_attrs`.

## Control Flow
- Execution or type checking enters `main` at line 70, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Revision directive `//@ revisions: with without` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.
- Targets the next trait solver integration path and often relies on `-Znext-solver` or revision-specific compile flags.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.
- Solver ambiguity, cycle caching, and canonical response behavior are sensitive to small changes in trait selection internals.

## Test/Build Signals
- Harness directive: `//@ revisions: with without`.
- Harness directive: `//@ compile-flags: -Znext-solver`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 67: the trait bound `A<X>: Trait<_, _, _>` is not satisfied`.
