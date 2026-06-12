# Research: sources/rust/tests/ui/traits/inheritance/cast.rs
## Purpose
This Rust UI test exercises supertrait inheritance in `sources/rust/tests/ui/traits/inheritance/cast.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: Testing that supertrait methods can be called on subtrait object types

## Important APIs/Data Structures
- Line 6: `trait Foo`.
- Line 7: `fn f`.
- Line 10: `trait Bar`.
- Line 11: `fn g`.
- Line 14: `struct A`.
- Line 19: `fn f`.
- Line 23: `fn g`.
- Line 26: `fn main`.
- Line 18: `impl Foo for A`.
- Line 22: `impl Bar for A`.
- Line 7: associated or free item `f`.
- Line 11: associated or free item `g`.
- Line 19: associated or free item `f`.
- Line 23: associated or free item `g`.

## Control Flow
- Execution or type checking enters `main` at line 26, where the fixture instantiates the relevant obligations.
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
- Harness directive: `//@ run-pass`.
- Inferred test mode: `run-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
