# Research: sources/rust/tests/ui/traits/inheritance/auto-xc.rs
## Purpose
This Rust UI test exercises supertrait inheritance in `sources/rust/tests/ui/traits/inheritance/auto-xc.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module.

## Important APIs/Data Structures
- Line 10: `struct A`.
- Line 12: `fn f`.
- Line 13: `fn g`.
- Line 14: `fn h`.
- Line 16: `fn f`.
- Line 22: `fn main`.
- Line 12: `impl Foo for A`.
- Line 13: `impl Bar for A`.
- Line 14: `impl Baz for A`.
- Line 16: associated or free item `f`.

## Control Flow
- Execution or type checking enters `main` at line 22, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- External crate dependency: `auto_xc as aux`.
- Imports `aux::{Foo, Bar, Baz, Quux}` into the test namespace.
- UI harness auxiliary build directive `//@ aux-build:auto_xc.rs` links another fixture crate.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Depends on one or more auxiliary fixtures and validates cross-crate trait behavior.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.

## Test/Build Signals
- Harness directive: `//@ run-pass`.
- Harness directive: `//@ aux-build:auto_xc.rs`.
- Inferred test mode: `run-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
