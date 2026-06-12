# Research: sources/rust/tests/ui/traits/const-traits/specialization/const-default-bound-non-const-specialized-bound.rs
## Purpose
This Rust UI test exercises const trait semantics, const-aware specialization in `sources/rust/tests/ui/traits/const-traits/specialization/const-default-bound-non-const-specialized-bound.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `const_trait_impl`, `rustc_attrs`, `min_specialization`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Tests that trait bounds on specializing trait impls must be `[const]` if the

## Important APIs/Data Structures
- Line 1: `trait bounds`.
- Line 1: `trait impls`.
- Line 9: `trait Specialize`.
- Line 11: `const trait`.
- Line 13: `const trait`.
- Line 14: `fn bar`.
- Line 17: `const Bar`.
- Line 21: `fn bar`.
- Line 29: `fn bar`.
- Line 32: `const trait`.
- Line 33: `fn baz`.
- Line 36: `const Baz`.
- Line 40: `fn baz`.
- Line 43: `const Baz`.
- Line 48: `fn baz`.
- Line 51: `fn main`.
- Line 17: `impl <T> const Bar for T`.
- Line 24: `impl <T> Bar for T //~ ERROR conflicting implementations of trait `Bar``.
- Line 36: `impl <T> const Baz for T`.
- Line 43: `impl <T> const Baz for T //~ ERROR conflicting implementations of trait `Baz``.
- Line 11: associated or free item `trait`.
- Line 13: associated or free item `trait`.
- Line 14: associated or free item `bar`.
- Line 21: associated or free item `bar`.
- Line 29: associated or free item `bar`.
- Line 32: associated or free item `trait`.
- Line 33: associated or free item `baz`.
- Line 40: associated or free item `baz`.
- Line 48: associated or free item `baz`.
- Line 51: associated or free item `main`.
- Feature gates under test: `const_trait_impl`, `rustc_attrs`, `min_specialization`.

## Control Flow
- Execution or type checking enters `main` at line 51, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Default impl/item declarations create a specialization lattice for the compiler to compare.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Exercises unstable const trait plumbing that connects parsing, feature gating, trait selection, and const-eval eligibility.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.
- Specialization ordering and constness interactions are fragile because overlap checks and default item inheritance must agree.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 2 total.
- Diagnostic sample: `Line 24: conflicting implementations of trait `Bar``.
- Diagnostic sample: `Line 43: conflicting implementations of trait `Baz``.
