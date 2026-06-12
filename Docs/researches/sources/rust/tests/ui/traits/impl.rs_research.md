# Research: sources/rust/tests/ui/traits/impl.rs
## Purpose
This Rust UI test exercises trait-system behavior in `sources/rust/tests/ui/traits/impl.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Test calling methods on an impl for a bare trait.

## Important APIs/Data Structures
- Line 12: `static mut`.
- Line 14: `trait T`.
- Line 15: `fn t`.
- Line 19: `fn foo`.
- Line 22: `fn bar`.
- Line 29: `struct Foo`.
- Line 32: `fn main`.
- Line 18: `impl <'a> dyn T+'a`.
- Line 27: `impl T for isize`.
- Line 30: `impl <'a> Bar<'a> for Foo`.
- Line 15: associated or free item `t`.
- Line 19: associated or free item `foo`.
- Line 22: associated or free item `bar`.
- Line 32: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 32, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- External crate dependency: `traitimpl`.
- Imports `traitimpl::Bar` into the test namespace.
- UI harness auxiliary build directive `//@ aux-build:traitimpl.rs` links another fixture crate.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Depends on one or more auxiliary fixtures and validates cross-crate trait behavior.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@ run-pass`.
- Harness directive: `//@ aux-build:traitimpl.rs`.
- Inferred test mode: `run-pass`.
- Expected diagnostic annotations: 1 total.
- Diagnostic sample: `Line 15: method `t` is never used`.
