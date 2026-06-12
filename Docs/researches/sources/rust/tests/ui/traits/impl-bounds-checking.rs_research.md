# Research: sources/rust/tests/ui/traits/impl-bounds-checking.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/impl-bounds-checking.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 1: `trait Clone2`.
- Line 2: `fn clone`.
- Line 6: `trait Getter`.
- Line 7: `fn get`.
- Line 11: `fn get`.
- Line 14: `fn main`.
- Line 10: `impl Getter<isize> for isize`.
- Line 2: associated or free item `clone`.
- Line 7: associated or free item `get`.
- Line 11: associated or free item `get`.
- Line 14: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 14, where the fixture instantiates the relevant obligations.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 10: `isize: Clone2` is not satisfied`.
