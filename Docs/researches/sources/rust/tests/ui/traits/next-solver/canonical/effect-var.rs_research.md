# Research: sources/rust/tests/ui/traits/next-solver/canonical/effect-var.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/canonical/effect-var.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `const_trait_impl`.

## Important APIs/Data Structures
- Line 6: `const trait`.
- Line 7: `fn foo`.
- Line 10: `trait Bar`.
- Line 12: `const Foo`.
- Line 13: `fn foo`.
- Line 16: `const Foo`.
- Line 17: `fn foo`.
- Line 20: `fn main`.
- Line 12: `impl const Foo for i32`.
- Line 16: `impl <T> const Foo for T where T: Bar`.
- Line 6: associated or free item `trait`.
- Line 7: associated or free item `foo`.
- Line 13: associated or free item `foo`.
- Line 17: associated or free item `foo`.
- Line 20: associated or free item `main`.
- Feature gates under test: `const_trait_impl`.

## Control Flow
- Execution or type checking enters `main` at line 20, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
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
