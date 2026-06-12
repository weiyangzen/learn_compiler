# Research: sources/rust/tests/ui/traits/dont-suggest-impl-as-closure-arg.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/dont-suggest-impl-as-closure-arg.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Suggestion to use impl trait in closure parameter is invalid, see issue 138932

## Important APIs/Data Structures
- Line 1: `trait in`.
- Line 2: `fn main`.
- Line 2: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 2, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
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
- Diagnostic sample: `Line 4: : the size for values of type `(dyn Fn() + 'static)` cannot be known at compilation time`.
