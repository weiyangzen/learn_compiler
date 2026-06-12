# Research: sources/rust/tests/ui/traits/next-solver/coherence/ambiguity-causes-canonical-state-ice-1.rs
## Purpose
This Rust UI test exercises next trait solver, regression coverage in `sources/rust/tests/ui/traits/next-solver/coherence/ambiguity-causes-canonical-state-ice-1.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `min_specialization`. An in-file comment frames the scenario as: A regression test for #124791. Computing ambiguity causes

## Important APIs/Data Structures
- Line 8: `trait Display`.
- Line 10: `trait ToOwned`.
- Line 11: `type Owned`.
- Line 15: `type Owned`.
- Line 18: `struct Cow`.
- Line 29: `trait ToString`.
- Line 30: `fn to_string`.
- Line 34: `fn to_string`.
- Line 38: `fn to_string`.
- Line 42: `type Owned`.
- Line 14: `impl <T> ToOwned for T`.
- Line 20: `impl <B: ?Sized> Display for Cow<B>`.
- Line 27: `impl Display for ()`.
- Line 33: `impl <T: Display + ?Sized> ToString for T`.
- Line 37: `impl ToString for Cow<str>`.
- Line 41: `impl ToOwned for str`.
- Line 11: associated or free item `Owned`.
- Line 15: associated or free item `Owned`.
- Line 30: associated or free item `to_string`.
- Line 34: associated or free item `to_string`.
- Line 38: associated or free item `to_string`.
- Line 42: associated or free item `Owned`.
- Feature gates under test: `min_specialization`.

## Control Flow
- Default impl/item declarations create a specialization lattice for the compiler to compare.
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
- Harness directive: `//@ compile-flags: -Znext-solver=coherence`.
- Harness directive: `//@ check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
