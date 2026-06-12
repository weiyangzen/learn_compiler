# Research: sources/rust/tests/ui/traits/method-on-unbounded-type-param.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/method-on-unbounded-type-param.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 1: `fn f`.
- Line 4: `fn g`.
- Line 7: `fn h`.
- Line 10: `trait T`.
- Line 12: `fn main`.
- Line 11: `impl <X: std::cmp::Ord> T for X`.
- Line 1: associated or free item `f`.
- Line 4: associated or free item `g`.
- Line 7: associated or free item `h`.
- Line 12: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 12, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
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
- Expected diagnostic annotations: 4 total.
- Diagnostic sample: `Line 2: E0599`.
- Diagnostic sample: `Line 5: E0599`.
- Diagnostic sample: `Line 8: E0599`.
- Diagnostic sample: `Line 14: E0599`.
