# Research: sources/rust/tests/ui/traits/copy-requires-all-fields-copy.rs
## Purpose
This Rust UI test exercises Copy trait obligations in `sources/rust/tests/ui/traits/copy-requires-all-fields-copy.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: ! Test that `Copy` cannot be implemented if any field doesn't implement `Copy`.

## Important APIs/Data Structures
- Line 3: `struct CantCopyThis`.
- Line 5: `struct IWantToCopyThis`.
- Line 12: `enum CantCopyThisEither`.
- Line 17: `enum IWantToCopyThisToo`.
- Line 24: `fn main`.
- Line 9: `impl Copy for IWantToCopyThis`.
- Line 21: `impl Copy for IWantToCopyThisToo`.
- Line 24: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 24, where the fixture instantiates the relevant obligations.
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
- Expected diagnostic annotations: 2 total.
- Diagnostic sample: `Line 10: the trait `Copy` cannot be implemented for this type`.
- Diagnostic sample: `Line 22: the trait `Copy` cannot be implemented for this type`.
