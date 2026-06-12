# Research: sources/rust/tests/ui/traits/next-solver/auto-with-drop_tracking_mir.rs
## Purpose
This Rust UI test exercises next trait solver in `sources/rust/tests/ui/traits/next-solver/auto-with-drop_tracking_mir.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `negative_impls`. An in-file comment frames the scenario as: [fail]~^ ERROR future cannot be sent between threads safely

## Important APIs/Data Structures
- Line 8: `struct NotSync`.
- Line 11: `fn foo`.
- Line 21: `fn bar`.
- Line 23: `fn main`.
- Line 24: `fn is_send`.
- Line 9: `impl !Sync for NotSync`.
- Line 11: associated or free item `foo`.
- Line 21: associated or free item `bar`.
- Line 23: associated or free item `main`.
- Line 24: associated or free item `is_send`.
- Feature gates under test: `negative_impls`.

## Control Flow
- Execution or type checking enters `main` at line 23, where the fixture instantiates the relevant obligations.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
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
- Harness directive: `//@ compile-flags: -Znext-solver`.
- Harness directive: `//@ edition: 2021`.
- Harness directive: `//@ revisions: pass fail`.
- Harness directive: `//@[pass] check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
