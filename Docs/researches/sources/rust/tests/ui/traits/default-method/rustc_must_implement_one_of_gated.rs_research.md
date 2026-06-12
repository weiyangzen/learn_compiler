# Research: sources/rust/tests/ui/traits/default-method/rustc_must_implement_one_of_gated.rs
## Purpose
This Rust UI test exercises default trait methods in `sources/rust/tests/ui/traits/default-method/rustc_must_implement_one_of_gated.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 5: `trait Equal`.
- Line 6: `fn eq`.
- Line 10: `fn neq`.
- Line 15: `fn main`.
- Line 6: associated or free item `eq`.
- Line 10: associated or free item `neq`.
- Line 15: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 15, where the fixture instantiates the relevant obligations.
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
- Expected diagnostic annotations: 3 total.
- Diagnostic sample: `Line 2: use of an internal attribute [E0658]`.
- Diagnostic sample: `Line 3: the `#[rustc_must_implement_one_of]` attribute is an internal implementation detail that will never be stable`.
- Diagnostic sample: `Line 4: the `#[rustc_must_implement_one_of]` attribute is used to change minimal complete definition of a trait. Its syntax and semantics a...`.
