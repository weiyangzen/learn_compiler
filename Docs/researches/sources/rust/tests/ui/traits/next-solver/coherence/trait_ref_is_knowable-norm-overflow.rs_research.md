# Research: sources/rust/tests/ui/traits/next-solver/coherence/trait_ref_is_knowable-norm-overflow.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/coherence/trait_ref_is_knowable-norm-overflow.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Coherence should handle overflow while normalizing for

## Important APIs/Data Structures
- Line 6: `trait Overflow`.
- Line 7: `type Assoc`.
- Line 13: `type Assoc`.
- Line 17: `trait Trait`.
- Line 19: `struct LocalTy`.
- Line 23: `fn main`.
- Line 9: `impl <T> Overflow for T`.
- Line 18: `impl <T: Copy> Trait for T`.
- Line 20: `impl Trait for <LocalTy as Overflow>::Assoc`.
- Line 7: associated or free item `Assoc`.
- Line 13: associated or free item `Assoc`.
- Line 23: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 23, where the fixture instantiates the relevant obligations.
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
- Harness directive: `//@ compile-flags: -Znext-solver`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 21: conflicting implementations of trait `Trait``.
