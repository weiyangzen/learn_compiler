# Research: sources/rust/tests/ui/traits/inheritance/cross-trait-call-xc.rs
## Purpose
This Rust UI test exercises supertrait inheritance in `sources/rust/tests/ui/traits/inheritance/cross-trait-call-xc.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module.

## Important APIs/Data Structures
- Line 9: `trait Bar`.
- Line 10: `fn g`.
- Line 14: `fn g`.
- Line 17: `fn main`.
- Line 13: `impl Bar for aux::A`.
- Line 10: associated or free item `g`.
- Line 14: associated or free item `g`.

## Control Flow
- Execution or type checking enters `main` at line 17, where the fixture instantiates the relevant obligations.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- External crate dependency: `xc_call as aux`.
- Imports `aux::Foo` into the test namespace.
- UI harness auxiliary build directive `//@ aux-build:xc_call.rs` links another fixture crate.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Depends on one or more auxiliary fixtures and validates cross-crate trait behavior.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.

## Test/Build Signals
- Harness directive: `//@ run-pass`.
- Harness directive: `//@ aux-build:xc_call.rs`.
- Inferred test mode: `run-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
