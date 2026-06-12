# Research: sources/rust/tests/ui/traits/final/dyn-compat.rs
## Purpose
This Rust UI test exercises final trait item experiments, dyn trait/object behavior in `sources/rust/tests/ui/traits/final/dyn-compat.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `final_associated_functions`.

## Important APIs/Data Structures
- Line 5: `trait FinalNoReceiver`.
- Line 6: `fn no_receiver`.
- Line 9: `trait FinalGeneric`.
- Line 10: `fn generic`.
- Line 13: `trait FinalSelfParam`.
- Line 14: `fn self_param`.
- Line 17: `trait FinalSelfReturn`.
- Line 18: `fn self_return`.
- Line 23: `struct S`.
- Line 30: `fn main`.
- Line 25: `impl FinalNoReceiver for S`.
- Line 26: `impl FinalGeneric for S`.
- Line 27: `impl FinalSelfParam for S`.
- Line 28: `impl FinalSelfReturn for S`.
- Line 30: associated or free item `main`.
- Feature gates under test: `final_associated_functions`.

## Control Flow
- Execution or type checking enters `main` at line 30, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Object-safety and dyn coercion tests can be affected by vtable layout, unsizing, and receiver adjustment changes.

## Test/Build Signals
- Harness directive: `//@ run-pass`.
- Inferred test mode: `run-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
