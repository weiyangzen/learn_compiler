# Research: sources/rust/tests/ui/traits/dyn-drop-principal.rs
## Purpose
This Rust UI test exercises dyn trait/object behavior in `sources/rust/tests/ui/traits/dyn-drop-principal.rs`. Its expected harness mode is run-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: Test that upcast works in `const`

## Important APIs/Data Structures
- Line 6: `const fn`.
- Line 10: `trait Bar`.
- Line 14: `const fn`.
- Line 18: `struct CallMe`.
- Line 21: `fn new`.
- Line 27: `fn drop`.
- Line 32: `fn goodbye`.
- Line 36: `fn main`.
- Line 56: `const fn`.
- Line 61: `static FOO`.
- Line 63: `const fn`.
- Line 68: `static BAR`.
- Line 12: `impl <T: Send + Sync> Bar for T`.
- Line 20: `impl <F: FnOnce()> CallMe<F>`.
- Line 26: `impl <F: FnOnce()> Drop for CallMe<F>`.
- Line 6: associated or free item `yeet_principal`.
- Line 14: associated or free item `yeet_principal_2`.
- Line 21: associated or free item `new`.
- Line 27: associated or free item `drop`.
- Line 32: associated or free item `goodbye`.
- Line 36: associated or free item `main`.
- Line 56: associated or free item `yeet_principal_3`.
- Line 63: associated or free item `yeet_principal_4`.

## Control Flow
- Execution or type checking enters `main` at line 36, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- Imports `std::{alloc::Layout, any::Any}` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- Object-safety and dyn coercion tests can be affected by vtable layout, unsizing, and receiver adjustment changes.

## Test/Build Signals
- Harness directive: `//@ run-pass`.
- Harness directive: `//@ check-run-results`.
- Inferred test mode: `run-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
