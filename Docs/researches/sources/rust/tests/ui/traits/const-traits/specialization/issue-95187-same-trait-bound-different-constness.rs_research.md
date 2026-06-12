# Research: sources/rust/tests/ui/traits/const-traits/specialization/issue-95187-same-trait-bound-different-constness.rs
## Purpose
This Rust UI test exercises const trait semantics, const-aware specialization, regression coverage in `sources/rust/tests/ui/traits/const-traits/specialization/issue-95187-same-trait-bound-different-constness.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `rustc_attrs`, `min_specialization`, `const_trait_impl`. An in-file comment frames the scenario as: Tests that `T: [const] Foo` in a specializing impl is treated as equivalent to

## Important APIs/Data Structures
- Line 12: `trait Specialize`.
- Line 14: `const trait`.
- Line 16: `const trait`.
- Line 17: `fn bar`.
- Line 24: `fn bar`.
- Line 27: `const Bar`.
- Line 32: `fn bar`.
- Line 35: `const trait`.
- Line 36: `fn baz`.
- Line 39: `const Baz`.
- Line 43: `fn baz`.
- Line 46: `const Baz`.
- Line 51: `fn baz`.
- Line 54: `fn main`.
- Line 20: `impl <T> Bar for T`.
- Line 27: `impl <T> const Bar for T`.
- Line 39: `impl <T> const Baz for T`.
- Line 46: `impl <T> const Baz for T`.
- Line 14: associated or free item `trait`.
- Line 16: associated or free item `trait`.
- Line 17: associated or free item `bar`.
- Line 24: associated or free item `bar`.
- Line 32: associated or free item `bar`.
- Line 35: associated or free item `trait`.
- Line 36: associated or free item `baz`.
- Line 43: associated or free item `baz`.
- Line 51: associated or free item `baz`.
- Line 54: associated or free item `main`.
- Feature gates under test: `rustc_attrs`, `min_specialization`, `const_trait_impl`.

## Control Flow
- Execution or type checking enters `main` at line 54, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Default impl/item declarations create a specialization lattice for the compiler to compare.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Exercises unstable const trait plumbing that connects parsing, feature gating, trait selection, and const-eval eligibility.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Specialization ordering and constness interactions are fragile because overlap checks and default item inheritance must agree.

## Test/Build Signals
- Harness directive: `//@ check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
