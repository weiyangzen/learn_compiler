# Research: sources/rust/tests/ui/traits/next-solver/cycles/coinduction/only-one-coinductive-step-needed-trait.rs
## Purpose
This Rust UI test exercises next trait solver, cycle handling in `sources/rust/tests/ui/traits/next-solver/cycles/coinduction/only-one-coinductive-step-needed-trait.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: #136824 changed cycles to be coinductive if they have at least

## Important APIs/Data Structures
- Line 16: `struct Foo`.
- Line 19: `trait SendIndir`.
- Line 22: `fn is_send`.
- Line 23: `fn main`.
- Line 17: `impl <T: SendIndir<Foo<T>>> Send for Foo<T>`.
- Line 20: `impl <T, U: Send> SendIndir<U> for T`.
- Line 22: associated or free item `is_send`.
- Line 23: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 23, where the fixture instantiates the relevant obligations.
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
- Solver ambiguity, cycle caching, and canonical response behavior are sensitive to small changes in trait selection internals.

## Test/Build Signals
- Harness directive: `//@ revisions: current next`.
- Harness directive: `//@ ignore-compare-mode-next-solver (explicit revisions)`.
- Harness directive: `//@[next] compile-flags: -Znext-solver`.
- Harness directive: `//@[next] check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
