# Research: sources/rust/tests/ui/traits/next-solver/cycles/fixpoint-rerun-all-cycle-heads.rs
## Purpose
This Rust UI test exercises next trait solver, cycle handling in `sources/rust/tests/ui/traits/next-solver/cycles/fixpoint-rerun-all-cycle-heads.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `rustc_attrs`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Check that we correctly rerun the trait solver for heads of cycles,

## Important APIs/Data Structures
- Line 5: `trait solver`.
- Line 8: `struct A`.
- Line 8: `const T`.
- Line 9: `struct B`.
- Line 9: `const T`.
- Line 10: `struct C`.
- Line 10: `const T`.
- Line 13: `trait Trait`.
- Line 14: `trait NotImplemented`.
- Line 57: `fn impls_trait`.
- Line 59: `fn check`.
- Line 64: `fn main`.
- Line 16: `impl <'a, 'b, T> Trait<'a, 'b> for A<T> where B<T>: Trait<'a, 'b>`.
- Line 21: `impl <'a, 'b, T> Trait<'a, 'b> for B<T>`.
- Line 35: `impl <'a, 'b, T> Trait<'a, 'b> for B<T>`.
- Line 44: `impl <'a, T> Trait<'a, 'static> for B<T>`.
- Line 52: `impl <'a, 'b, T> Trait<'a, 'b> for C<T>`.
- Line 57: associated or free item `impls_trait`.
- Line 59: associated or free item `check`.
- Line 64: associated or free item `main`.
- Feature gates under test: `rustc_attrs`.

## Control Flow
- Execution or type checking enters `main` at line 64, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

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
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 61: lifetime may not live long enough`.
