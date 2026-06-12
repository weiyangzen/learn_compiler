# Research: sources/rust/tests/ui/traits/next-solver/cycles/leak-check-coinductive-cycle.rs
## Purpose
This Rust UI test exercises next trait solver, cycle handling in `sources/rust/tests/ui/traits/next-solver/cycles/leak-check-coinductive-cycle.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `rustc_attrs`. An in-file comment frames the scenario as: This infers to `impls_trait::<(&'static (), &'static ()), i32>();`

## Important APIs/Data Structures
- Line 6: `trait Trait`.
- Line 20: `fn impls_trait`.
- Line 22: `fn main`.
- Line 7: `impl <'a, 'b, T> Trait<T> for (&'a (), &'b ())`.
- Line 13: `impl Trait<i32> for &'static ()`.
- Line 14: `impl <'a> Trait<u32> for &'a ()`.
- Line 20: associated or free item `impls_trait`.
- Line 22: associated or free item `main`.
- Feature gates under test: `rustc_attrs`.

## Control Flow
- Execution or type checking enters `main` at line 22, where the fixture instantiates the relevant obligations.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Targets the next trait solver integration path and often relies on `-Znext-solver` or revision-specific compile flags.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Solver ambiguity, cycle caching, and canonical response behavior are sensitive to small changes in trait selection internals.

## Test/Build Signals
- Harness directive: `//@ compile-flags: -Znext-solver`.
- Harness directive: `//@ check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
