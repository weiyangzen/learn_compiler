# Research: sources/rust/tests/ui/traits/inheritance/self.rs
## Purpose
This Rust UI test exercises supertrait inheritance in `sources/rust/tests/ui/traits/inheritance/self.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module.

## Important APIs/Data Structures
- Line 2: `trait Foo`.
- Line 3: `fn f`.
- Line 6: `trait Bar`.
- Line 7: `fn g`.
- Line 10: `struct S`.
- Line 15: `fn f`.
- Line 21: `fn g`.
- Line 26: `fn main`.
- Line 14: `impl Foo<S> for S`.
- Line 20: `impl Bar for S`.
- Line 3: associated or free item `f`.
- Line 7: associated or free item `g`.
- Line 15: associated or free item `f`.
- Line 21: associated or free item `g`.

## Control Flow
- Execution or type checking enters `main` at line 26, where the fixture instantiates the relevant obligations.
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
