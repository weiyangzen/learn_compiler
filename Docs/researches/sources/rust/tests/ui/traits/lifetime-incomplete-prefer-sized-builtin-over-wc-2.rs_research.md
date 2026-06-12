# Research: sources/rust/tests/ui/traits/lifetime-incomplete-prefer-sized-builtin-over-wc-2.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/lifetime-incomplete-prefer-sized-builtin-over-wc-2.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: Exercises change in <https://github.com/rust-lang/rust/pull/138176>.

## Important APIs/Data Structures
- Line 8: `trait Trait`.
- Line 11: `fn is_sized`.
- Line 13: `fn normal_ref`.
- Line 20: `struct MyRef`.
- Line 21: `fn my_ref`.
- Line 28: `fn main`.
- Line 9: `impl <T> Trait<T> for T`.
- Line 11: associated or free item `is_sized`.
- Line 13: associated or free item `normal_ref`.
- Line 21: associated or free item `my_ref`.
- Line 28: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 28, where the fixture instantiates the relevant obligations.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- Revision directive `//@ revisions: current next` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.

## Test/Build Signals
- Harness directive: `//@ check-pass`.
- Harness directive: `//@ revisions: current next`.
- Harness directive: `//@ ignore-compare-mode-next-solver (explicit revisions)`.
- Harness directive: `//@[next] compile-flags: -Znext-solver`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
