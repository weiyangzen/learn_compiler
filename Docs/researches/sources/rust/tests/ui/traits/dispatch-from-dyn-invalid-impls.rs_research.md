# Research: sources/rust/tests/ui/traits/dispatch-from-dyn-invalid-impls.rs
## Purpose
This Rust UI test exercises dyn trait/object behavior in `sources/rust/tests/ui/traits/dispatch-from-dyn-invalid-impls.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `unsize`, `dispatch_from_dyn`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: ! Test various invalid implementations of DispatchFromDyn trait.

## Important APIs/Data Structures
- Line 3: `trait used`.
- Line 17: `struct WrapperWithExtraField`.
- Line 27: `struct MultiplePointers`.
- Line 28: `const T`.
- Line 29: `const T`.
- Line 40: `struct NothingToCoerce`.
- Line 49: `struct HasReprC`.
- Line 60: `struct OverAlignedZst`.
- Line 62: `struct OverAligned`.
- Line 71: `fn main`.
- Line 19: `impl <T, U> DispatchFromDyn<WrapperWithExtraField<U>> for WrapperWithExtraField<T>`.
- Line 32: `impl <T: ?Sized, U: ?Sized> DispatchFromDyn<MultiplePointers<U>> for MultiplePointers<T>`.
- Line 44: `impl <T: ?Sized, U: ?Sized> DispatchFromDyn<NothingToCoerce<T>> for NothingToCoerce<U>`.
- Line 51: `impl <T: ?Sized, U: ?Sized> DispatchFromDyn<HasReprC<U>> for HasReprC<T>`.
- Line 64: `impl <T: ?Sized, U: ?Sized> DispatchFromDyn<OverAligned<U>> for OverAligned<T>`.
- Line 71: associated or free item `main`.
- Feature gates under test: `unsize`, `dispatch_from_dyn`.

## Control Flow
- Execution or type checking enters `main` at line 71, where the fixture instantiates the relevant obligations.
- Const-trait obligations are introduced through const impls, `~const` bounds, const contexts, or feature gates.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `std::marker::{PhantomData, Unsize}` into the test namespace.
- Imports `std::ops::DispatchFromDyn` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.
- Object-safety and dyn coercion tests can be affected by vtable layout, unsizing, and receiver adjustment changes.

## Test/Build Signals
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 5 total.
- Diagnostic sample: `Line 20: [E0378]`.
- Diagnostic sample: `Line 33: implementing `DispatchFromDyn` does not allow multiple fields to be coerced`.
- Diagnostic sample: `Line 45: implementing `DispatchFromDyn` requires a field to be coerced`.
- Diagnostic sample: `Line 52: [E0378]`.
- Diagnostic sample: `Line 65: [E0378]`.
