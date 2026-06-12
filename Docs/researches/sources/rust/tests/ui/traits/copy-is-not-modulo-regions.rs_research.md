# Research: sources/rust/tests/ui/traits/copy-is-not-modulo-regions.rs
## Purpose
This Rust UI test exercises Copy trait obligations in `sources/rust/tests/ui/traits/copy-is-not-modulo-regions.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: [not_static]~^ ERROR the trait `Copy` cannot be implemented for this type

## Important APIs/Data Structures
- Line 5: `struct Foo`.
- Line 10: `struct Bar`.
- Line 19: `fn main`.
- Line 7: `impl Copy for Foo<'static>`.
- Line 13: `impl <'any> Copy for Bar<'any>`.
- Line 17: `impl <'any> Copy for Bar<'static>`.
- Line 19: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 19, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- Revision directive `//@ revisions: not_static yes_static` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.

## Test/Build Signals
- Harness directive: `//@ revisions: not_static yes_static`.
- Harness directive: `//@[yes_static] check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
