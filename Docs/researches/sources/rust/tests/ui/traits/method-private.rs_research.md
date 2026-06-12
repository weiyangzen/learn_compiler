# Research: sources/rust/tests/ui/traits/method-private.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/method-private.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 3: `trait Bar`.
- Line 4: `fn method`.
- Line 7: `struct Foo`.
- Line 10: `fn method`.
- Line 14: `fn method`.
- Line 18: `fn main`.
- Line 9: `impl Foo`.
- Line 13: `impl Bar for Foo`.
- Line 4: associated or free item `method`.
- Line 10: associated or free item `method`.
- Line 14: associated or free item `method`.
- Line 18: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 18, where the fixture instantiates the relevant obligations.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Declares module `inner`, either inline or as a sibling fixture module.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@ edition:2015`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 20: is private`.
