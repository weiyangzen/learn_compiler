# Research: sources/rust/tests/ui/traits/next-solver/coroutine.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/coroutine.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `coroutine_trait`, `coroutines`. An in-file comment frames the scenario as: [fail]~^ ERROR Coroutine<A>` is not satisfied

## Important APIs/Data Structures
- Line 10: `struct A`.
- Line 11: `struct B`.
- Line 12: `struct C`.
- Line 14: `fn needs_coroutine`.
- Line 17: `fn main`.
- Line 28: `fn main`.
- Line 14: associated or free item `needs_coroutine`.
- Line 17: associated or free item `main`.
- Line 28: associated or free item `main`.
- Feature gates under test: `coroutine_trait`, `coroutines`.

## Control Flow
- Execution or type checking enters `main` at line 17, where the fixture instantiates the relevant obligations.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- Imports `std::ops::Coroutine` into the test namespace.
- Revision directive `//@ revisions: pass fail` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.
- Targets the next trait solver integration path and often relies on `-Znext-solver` or revision-specific compile flags.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Solver ambiguity, cycle caching, and canonical response behavior are sensitive to small changes in trait selection internals.

## Test/Build Signals
- Harness directive: `//@ compile-flags: -Znext-solver --diagnostic-width=300`.
- Harness directive: `//@ edition: 2021`.
- Harness directive: `//@ revisions: pass fail`.
- Harness directive: `//@[pass] check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
