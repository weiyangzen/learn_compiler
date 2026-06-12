# Research: sources/rust/tests/ui/traits/inheritance/cast-without-call-to-supertrait.rs
## Purpose
This Rust UI test exercises supertrait inheritance in `sources/rust/tests/ui/traits/inheritance/cast-without-call-to-supertrait.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: Testing that we can cast to a subtrait and call subtrait

## Important APIs/Data Structures
- Line 7: `trait Foo`.
- Line 8: `fn f`.
- Line 11: `trait Bar`.
- Line 12: `fn g`.
- Line 15: `struct A`.
- Line 20: `fn f`.
- Line 24: `fn g`.
- Line 27: `fn main`.
- Line 19: `impl Foo for A`.
- Line 23: `impl Bar for A`.
- Line 8: associated or free item `f`.
- Line 12: associated or free item `g`.
- Line 20: associated or free item `f`.
- Line 24: associated or free item `g`.

## Control Flow
- Execution or type checking enters `main` at line 27, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.

## Test/Build Signals
- Harness directive: `//@ run-pass`.
- Inferred test mode: `run-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
