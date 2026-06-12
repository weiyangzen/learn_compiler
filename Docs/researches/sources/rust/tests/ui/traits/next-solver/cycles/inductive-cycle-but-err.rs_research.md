# Research: sources/rust/tests/ui/traits/next-solver/cycles/inductive-cycle-but-err.rs
## Purpose
This Rust UI test exercises next trait solver, cycle handling in `sources/rust/tests/ui/traits/next-solver/cycles/inductive-cycle-but-err.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `trivial_bounds`, `marker_trait_attr`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: This previously triggered a bug in the provisional cache.

## Important APIs/Data Structures
- Line 18: `struct MultipleCandidates`.
- Line 19: `struct MultipleNested`.
- Line 20: `struct DoesNotImpl`.
- Line 23: `trait Trait`.
- Line 51: `fn impls_trait`.
- Line 53: `fn main`.
- Line 55: `trait bound`.
- Line 26: `impl Trait for MultipleCandidates`.
- Line 32: `impl Trait for MultipleCandidates`.
- Line 43: `impl Trait for MultipleNested`.
- Line 51: associated or free item `impls_trait`.
- Line 53: associated or free item `main`.
- Feature gates under test: `trivial_bounds`, `marker_trait_attr`.

## Control Flow
- Execution or type checking enters `main` at line 53, where the fixture instantiates the relevant obligations.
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
- Expected diagnostic annotations: 3 total.
- Diagnostic sample: `Line 44: overflow evaluating the requirement `MultipleNested: Trait``.
- Diagnostic sample: `Line 47: overflow evaluating the requirement `MultipleCandidates: Trait``.
- Diagnostic sample: `Line 55: the trait bound `MultipleCandidates: Trait` is not satisfied`.
