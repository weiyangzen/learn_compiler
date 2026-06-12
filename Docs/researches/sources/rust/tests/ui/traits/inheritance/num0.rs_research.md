# Research: sources/rust/tests/ui/traits/inheritance/num0.rs
## Purpose
This Rust UI test exercises supertrait inheritance in `sources/rust/tests/ui/traits/inheritance/num0.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: Extending Num and using inherited static methods

## Important APIs/Data Structures
- Line 3: `static methods`.
- Line 6: `trait NumCast`.
- Line 7: `fn from`.
- Line 10: `trait Num`.
- Line 11: `fn from_int`.
- Line 12: `fn gt`.
- Line 15: `trait NumExt`.
- Line 17: `fn greater_than_one`.
- Line 21: `fn main`.
- Line 7: associated or free item `from`.
- Line 11: associated or free item `from_int`.
- Line 12: associated or free item `gt`.
- Line 17: associated or free item `greater_than_one`.

## Control Flow
- Execution or type checking enters `main` at line 21, where the fixture instantiates the relevant obligations.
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
