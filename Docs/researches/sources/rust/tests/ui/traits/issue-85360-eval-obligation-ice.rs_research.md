# Research: sources/rust/tests/ui/traits/issue-85360-eval-obligation-ice.rs
## Purpose
This Rust UI test exercises regression coverage in `sources/rust/tests/ui/traits/issue-85360-eval-obligation-ice.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `rustc_attrs`. The inline `//~` annotations define the diagnostics that must remain stable.

## Important APIs/Data Structures
- Line 8: `fn main`.
- Line 17: `fn test`.
- Line 19: `fn make`.
- Line 23: `struct DerefWrap`.
- Line 26: `type Target`.
- Line 27: `fn deref`.
- Line 32: `struct Storage`.
- Line 36: `type ReadStorage`.
- Line 38: `trait Component`.
- Line 39: `type Storage`.
- Line 42: `struct VecStorage`.
- Line 44: `struct Pos`.
- Line 47: `type Storage`.
- Line 50: `struct GenericComp`.
- Line 55: `type Storage`.
- Line 58: `struct GenericComp2`.
- Line 63: `type Storage`.
- Line 66: `struct ReadData`.
- 15 additional named declarations are present in the source.
- Line 25: `impl <T> core::ops::Deref for DerefWrap<T>`.
- Line 46: `impl Component for Pos`.
- Line 54: `impl <T: 'static> Component for GenericComp<T>`.
- Line 62: `impl <T: 'static> Component for GenericComp2<T> where for<'a> &'a bool: 'a`.
- Line 78: `impl System for Sys`.
- Line 96: `impl <'a, T, D> ParJoin for &'a Storage<T, D>`.
- Line 104: `impl <A, B> ParJoin for (A, B)`.
- Line 115: `impl <T: 'static> SystemData for ReadStorage<T>`.
- Line 134: `impl <T> CastFrom<T> for dyn Any`.
- Line 8: associated or free item `main`.
- Line 17: associated or free item `test`.
- Line 19: associated or free item `make`.
- Line 26: associated or free item `Target`.
- Line 27: associated or free item `deref`.
- Line 36: associated or free item `ReadStorage`.
- Line 39: associated or free item `Storage`.
- Line 47: associated or free item `Storage`.
- Line 55: associated or free item `Storage`.
- Line 63: associated or free item `Storage`.
- Feature gates under test: `rustc_attrs`.

## Control Flow
- Execution or type checking enters `main` at line 8, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Where-clauses feed the trait solver with explicit obligations, projection constraints, or lifetime relations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `core::any::Any` into the test namespace.
- Imports `core::marker::PhantomData` into the test namespace.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@ edition: 2021`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 2 total.
- Diagnostic sample: `Line 10: evaluate(Binder { value: TraitPredicate(<MaskedStorage<GenericComp<Pos>> as std::marker::Sized>, polarity:Positive), bound_vars: [...`.
- Diagnostic sample: `Line 13: evaluate(Binder { value: TraitPredicate(<MaskedStorage<GenericComp2<Pos>> as std::marker::Sized>, polarity:Positive), bound_vars:...`.
