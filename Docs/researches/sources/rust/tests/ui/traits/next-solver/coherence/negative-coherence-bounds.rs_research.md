# Research: sources/rust/tests/ui/traits/next-solver/coherence/negative-coherence-bounds.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/coherence/negative-coherence-bounds.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `specialization`, `with_negative_coherence`. An in-file comment frames the scenario as: This test verifies that negative trait predicate cannot be satisfied from a

## Important APIs/Data Structures
- Line 3: `trait predicate`.
- Line 9: `type Item`.
- Line 15: `trait BoxIter`.
- Line 16: `type Item`.
- Line 18: `fn last`.
- Line 22: `type Item`.
- Line 24: `fn last`.
- Line 34: `fn last`.
- Line 39: `fn main`.
- Line 21: `impl <I: Iterator + ?Sized> BoxIter for Box<I>`.
- Line 33: `impl <I: Iterator> BoxIter for Box<I>`.
- Line 16: associated or free item `Item`.
- Line 18: associated or free item `last`.
- Line 22: associated or free item `Item`.
- Line 24: associated or free item `last`.
- Line 34: associated or free item `last`.
- Line 39: associated or free item `main`.
- Feature gates under test: `specialization`, `with_negative_coherence`.

## Control Flow
- Execution or type checking enters `main` at line 39, where the fixture instantiates the relevant obligations.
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
- Harness directive: `//@ check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
