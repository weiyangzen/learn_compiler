# Research: sources/rust/tests/ui/traits/next-solver/alias-bound-preference.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/alias-bound-preference.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: A test for https://github.com/rust-lang/trait-system-refactor-initiative/issues/45.

## Important APIs/Data Structures
- Line 7: `trait Trait`.
- Line 8: `type Assoc`.
- Line 11: `type Assoc`.
- Line 13: `fn prefer_alias_bound_projection`.
- Line 18: `type of`.
- Line 24: `fn impl_trait`.
- Line 28: `fn main`.
- Line 33: `type of`.
- Line 10: `impl <T: Into<u32>> Trait for T`.
- Line 8: associated or free item `Assoc`.
- Line 11: associated or free item `Assoc`.
- Line 13: associated or free item `prefer_alias_bound_projection`.
- Line 24: associated or free item `impl_trait`.
- Line 28: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 28, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- Revision directive `//@ revisions: old next` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.
- Targets the next trait solver integration path and often relies on `-Znext-solver` or revision-specific compile flags.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Solver ambiguity, cycle caching, and canonical response behavior are sensitive to small changes in trait selection internals.

## Test/Build Signals
- Harness directive: `//@ revisions: old next`.
- Harness directive: `//@[next] compile-flags: -Znext-solver`.
- Harness directive: `//@ run-pass`.
- Inferred test mode: `run-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
