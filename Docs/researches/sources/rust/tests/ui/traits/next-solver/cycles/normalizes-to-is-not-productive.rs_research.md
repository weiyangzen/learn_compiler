# Research: sources/rust/tests/ui/traits/next-solver/cycles/normalizes-to-is-not-productive.rs
## Purpose
This Rust UI test exercises next trait solver, cycle handling in `sources/rust/tests/ui/traits/next-solver/cycles/normalizes-to-is-not-productive.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Make sure that stepping into impl where-clauses of `NormalizesTo`

## Important APIs/Data Structures
- Line 8: `trait Bound`.
- Line 9: `fn method`.
- Line 12: `fn method`.
- Line 14: `trait Trait`.
- Line 15: `type Assoc`.
- Line 18: `struct Foo`.
- Line 21: `type Assoc`.
- Line 24: `type Assoc`.
- Line 27: `fn impls_bound`.
- Line 40: `fn generic`.
- Line 43: `trait bound`.
- Line 48: `trait bound`.
- Line 50: `fn main`.
- Line 11: `impl Bound for u32`.
- Line 20: `impl Trait<u32> for Foo`.
- Line 23: `impl <T: Bound, U> Trait<U> for T`.
- Line 9: associated or free item `method`.
- Line 12: associated or free item `method`.
- Line 15: associated or free item `Assoc`.
- Line 21: associated or free item `Assoc`.
- Line 24: associated or free item `Assoc`.
- Line 27: associated or free item `impls_bound`.
- Line 40: associated or free item `generic`.
- Line 50: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 50, where the fixture instantiates the relevant obligations.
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
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.
- Solver ambiguity, cycle caching, and canonical response behavior are sensitive to small changes in trait selection internals.

## Test/Build Signals
- Harness directive: `//@ ignore-compare-mode-next-solver (explicit)`.
- Harness directive: `//@ compile-flags: -Znext-solver`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 2 total.
- Diagnostic sample: `Line 43: the trait bound `Foo: Bound` is not satisfied`.
- Diagnostic sample: `Line 48: the trait bound `Foo: Bound` is not satisfied`.
