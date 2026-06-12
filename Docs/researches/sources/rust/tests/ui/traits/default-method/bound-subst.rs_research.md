# Research: sources/rust/tests/ui/traits/default-method/bound-subst.rs
## Purpose
This Rust UI test exercises default trait methods in `sources/rust/tests/ui/traits/default-method/bound-subst.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module.

## Important APIs/Data Structures
- Line 4: `trait A`.
- Line 5: `fn g`.
- Line 11: `fn f`.
- Line 15: `fn main`.
- Line 8: `impl A<i32> for i32`.
- Line 9: `impl <T> A<T> for u32`.
- Line 5: associated or free item `g`.
- Line 11: associated or free item `f`.

## Control Flow
- Execution or type checking enters `main` at line 15, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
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
