# Research: sources/rust/tests/ui/traits/next-solver/assembly/ambiguity-due-to-uniquification-3.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/assembly/ambiguity-due-to-uniquification-3.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `rustc_attrs`. An in-file comment frames the scenario as: Regression test from trait-system-refactor-initiative#27.

## Important APIs/Data Structures
- Line 9: `type inference`.
- Line 10: `type containing`.
- Line 16: `trait Trait`.
- Line 19: `trait Object`.
- Line 22: `struct Inv`.
- Line 23: `fn foo`.
- Line 24: `fn impls_trait`.
- Line 26: `fn bar`.
- Line 29: `type annotations`.
- Line 33: `fn main`.
- Line 17: `impl <T> Trait<T> for ()`.
- Line 23: associated or free item `foo`.
- Line 24: associated or free item `impls_trait`.
- Line 26: associated or free item `bar`.
- Line 33: associated or free item `main`.
- Feature gates under test: `rustc_attrs`.

## Control Flow
- Execution or type checking enters `main` at line 33, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- Revision directive `//@ revisions: current next` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.
- Targets the next trait solver integration path and often relies on `-Znext-solver` or revision-specific compile flags.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Solver ambiguity, cycle caching, and canonical response behavior are sensitive to small changes in trait selection internals.

## Test/Build Signals
- Harness directive: `//@ revisions: current next`.
- Harness directive: `//@[next] compile-flags: -Znext-solver`.
- Harness directive: `//@ ignore-compare-mode-next-solver (explicit revisions)`.
- Harness directive: `//@[current] check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
