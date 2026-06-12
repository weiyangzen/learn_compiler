# Research: sources/rust/tests/ui/traits/inheritance/multiple-params.rs
## Purpose
This Rust UI test exercises supertrait inheritance in `sources/rust/tests/ui/traits/inheritance/multiple-params.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: Multiple type params, multiple levels of inheritance

## Important APIs/Data Structures
- Line 4: `trait A`.
- Line 4: `fn a`.
- Line 5: `trait B`.
- Line 5: `fn b`.
- Line 6: `trait C`.
- Line 6: `fn c`.
- Line 8: `struct S`.
- Line 10: `fn a`.
- Line 11: `fn b`.
- Line 12: `fn c`.
- Line 14: `type params`.
- Line 15: `fn f`.
- Line 23: `fn main`.
- Line 10: `impl A for S`.
- Line 11: `impl B for S`.
- Line 12: `impl C for S`.
- Line 15: associated or free item `f`.

## Control Flow
- Execution or type checking enters `main` at line 23, where the fixture instantiates the relevant obligations.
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
