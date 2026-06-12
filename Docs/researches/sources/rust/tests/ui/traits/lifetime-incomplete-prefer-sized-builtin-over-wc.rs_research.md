# Research: sources/rust/tests/ui/traits/lifetime-incomplete-prefer-sized-builtin-over-wc.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/lifetime-incomplete-prefer-sized-builtin-over-wc.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Exercises change in <https://github.com/rust-lang/rust/pull/138176>.

## Important APIs/Data Structures
- Line 7: `struct MyType`.
- Line 9: `fn is_sized`.
- Line 11: `fn foo`.
- Line 24: `fn main`.
- Line 9: associated or free item `is_sized`.
- Line 11: associated or free item `foo`.
- Line 24: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 24, where the fixture instantiates the relevant obligations.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Revision directive `//@ revisions: current next` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@ revisions: current next`.
- Harness directive: `//@ ignore-compare-mode-next-solver (explicit revisions)`.
- Harness directive: `//@[next] compile-flags: -Znext-solver`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 21: lifetime may not live long enough`.
