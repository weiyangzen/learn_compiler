# Research: sources/rust/tests/ui/traits/duplicate-generic-parameter-error-86756.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/duplicate-generic-parameter-error-86756.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: https://github.com/rust-lang/rust/issues/86756

## Important APIs/Data Structures
- Line 3: `trait Foo`.
- Line 6: `fn eq`.
- Line 10: `trait objects`.
- Line 14: `fn main`.
- Line 6: associated or free item `eq`.
- Line 14: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 14, where the fixture instantiates the relevant obligations.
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
- Object-safety and dyn coercion tests can be affected by vtable layout, unsizing, and receiver adjustment changes.

## Test/Build Signals
- Harness directive: `//@ edition: 2015`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 5 total.
- Diagnostic sample: `Line 4: the name `T` is already used for a generic parameter in this item's generic parameters`.
- Diagnostic sample: `Line 8: cannot find type `dyn` in this scope`.
- Diagnostic sample: `Line 9: missing generics for trait `Foo``.
- Diagnostic sample: `Line 10: trait objects without an explicit `dyn` are deprecated`.
- Diagnostic sample: `Line 11: this is accepted in the current edition`.
