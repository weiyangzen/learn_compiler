# Research: sources/rust/tests/ui/traits/multidispatch-infer-convert-target.rs
## Purpose
This Rust UI test exercises multi-dispatch inference in `sources/rust/tests/ui/traits/multidispatch-infer-convert-target.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Test that we can infer the Target based on the Self or vice versa.

## Important APIs/Data Structures
- Line 7: `trait Convert`.
- Line 8: `fn convert`.
- Line 12: `fn convert`.
- Line 18: `fn convert`.
- Line 23: `fn test`.
- Line 30: `fn main`.
- Line 11: `impl Convert<u32> for i16`.
- Line 17: `impl Convert<i16> for u32`.
- Line 8: associated or free item `convert`.
- Line 12: associated or free item `convert`.
- Line 18: associated or free item `convert`.
- Line 23: associated or free item `test`.
- Line 30: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 30, where the fixture instantiates the relevant obligations.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `std::mem` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@ run-pass`.
- Inferred test mode: `run-pass`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 8: method `convert` is never used`.
