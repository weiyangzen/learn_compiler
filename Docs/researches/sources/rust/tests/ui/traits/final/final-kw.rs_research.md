# Research: sources/rust/tests/ui/traits/final/final-kw.rs
## Purpose
This Rust UI test exercises final trait item experiments in `sources/rust/tests/ui/traits/final/final-kw.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 4: `trait Trait`.
- Line 5: `fn foo`.
- Line 6: `trait functions`.
- Line 9: `fn main`.
- Line 9: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 9, where the fixture instantiates the relevant obligations.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Revision directive `//@ revisions: ungated gated` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@ revisions: ungated gated`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 6: `final` on trait functions is experimental`.
