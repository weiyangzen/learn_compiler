# Research: sources/rust/tests/ui/traits/negative-impls/negative-impl-normalizes-to.rs
## Purpose
This Rust UI test exercises negative impl coherence in `sources/rust/tests/ui/traits/negative-impls/negative-impl-normalizes-to.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `negative_impls`. An in-file comment frames the scenario as: Check that negative impls for traits with associated types

## Important APIs/Data Structures
- Line 9: `trait Trait`.
- Line 10: `type Assoc`.
- Line 13: `struct Local`.
- Line 16: `type Assoc`.
- Line 19: `trait NoOverlap`.
- Line 23: `fn main`.
- Line 14: `impl !Trait for Local<u32>`.
- Line 15: `impl Trait for Local<i32>`.
- Line 20: `impl <T: Trait<Assoc = u32>> NoOverlap for T`.
- Line 21: `impl <T> NoOverlap for Local<T>`.
- Line 10: associated or free item `Assoc`.
- Line 16: associated or free item `Assoc`.
- Line 23: associated or free item `main`.
- Feature gates under test: `negative_impls`.

## Control Flow
- Execution or type checking enters `main` at line 23, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- Revision directive `//@ revisions: current next` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.

## Test/Build Signals
- Harness directive: `//@ revisions: current next`.
- Harness directive: `//@ ignore-compare-mode-next-solver (explicit revisions)`.
- Harness directive: `//@[next] compile-flags: -Znext-solver`.
- Harness directive: `//@ check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
