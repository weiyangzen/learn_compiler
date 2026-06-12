# Research: sources/rust/tests/ui/traits/dyn-drop-principal-with-projections.rs
## Purpose
This Rust UI test exercises dyn trait/object behavior in `sources/rust/tests/ui/traits/dyn-drop-principal-with-projections.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module.

## Important APIs/Data Structures
- Line 3: `trait Tr`.
- Line 4: `type Assoc`.
- Line 8: `type Assoc`.
- Line 11: `fn main`.
- Line 7: `impl Tr for ()`.
- Line 4: associated or free item `Assoc`.
- Line 8: associated or free item `Assoc`.
- Line 11: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 11, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Object-safety and dyn coercion tests can be affected by vtable layout, unsizing, and receiver adjustment changes.

## Test/Build Signals
- Harness directive: `//@ check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
