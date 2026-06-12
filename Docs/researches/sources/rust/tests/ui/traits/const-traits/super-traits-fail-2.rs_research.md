# Research: sources/rust/tests/ui/traits/const-traits/super-traits-fail-2.rs
## Purpose
This Rust UI test exercises const trait semantics in `sources/rust/tests/ui/traits/const-traits/super-traits-fail-2.rs`. Its expected harness mode is compile-pass or UI harness default, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `const_trait_impl`. An in-file comment frames the scenario as: [ny]~^ ERROR: `[const]` can only be applied to `const` traits

## Important APIs/Data Structures
- Line 5: `const trait`.
- Line 5: `fn a`.
- Line 6: `trait Foo`.
- Line 6: `fn a`.
- Line 8: `const trait`.
- Line 14: `trait Bar`.
- Line 20: `const fn`.
- Line 22: `trait bound`.
- Line 23: `const method`.
- Line 26: `fn main`.
- Line 20: associated or free item `foo`.
- Line 26: associated or free item `main`.
- Feature gates under test: `const_trait_impl`.

## Control Flow
- Execution or type checking enters `main` at line 26, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- Revision directive `//@ revisions: yy yn ny nn` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.
- Exercises unstable const trait plumbing that connects parsing, feature gating, trait selection, and const-eval eligibility.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.

## Test/Build Signals
- Harness directive: `//@ compile-flags: -Znext-solver`.
- Harness directive: `//@ revisions: yy yn ny nn`.
- Inferred test mode: `compile-pass or UI harness default`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
