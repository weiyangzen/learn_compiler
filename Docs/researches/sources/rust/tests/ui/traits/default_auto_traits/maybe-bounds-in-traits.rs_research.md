# Research: sources/rust/tests/ui/traits/default_auto_traits/maybe-bounds-in-traits.rs
## Purpose
This Rust UI test exercises default auto trait bounds in `sources/rust/tests/ui/traits/default_auto_traits/maybe-bounds-in-traits.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `auto_traits`, `associated_type_defaults`, `generic_const_items`, `lang_items`, `more_maybe_bounds`, `negative_impls`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Omit `T: ?Leak`.

## Important APIs/Data Structures
- Line 18: `trait Copy`.
- Line 21: `trait PointeeSized`.
- Line 24: `trait MetaSized`.
- Line 27: `trait Sized`.
- Line 30: `trait LegacyReceiver`.
- Line 36: `trait Leak`.
- Line 38: `struct NonLeakS`.
- Line 40: `struct LeakS`.
- Line 45: `trait MaybeLeak`.
- Line 48: `trait LeakT`.
- Line 50: `trait bound`.
- Line 56: `trait Test1`.
- Line 57: `type Leak1`.
- Line 58: `type Leak2`.
- Line 59: `trait bound`.
- Line 62: `trait Test2`.
- Line 63: `type MaybeLeak1`.
- Line 64: `type MaybeLeak2`.
- 6 additional named declarations are present in the source.
- Line 31: `impl <T: ?Sized + ?Leak> LegacyReceiver for &T`.
- Line 33: `impl <T: ?Sized> LegacyReceiver for &mut T`.
- Line 39: `impl !Leak for NonLeakS`.
- Line 46: `impl MaybeLeak for NonLeakS`.
- Line 49: `impl LeakT for NonLeakS`.
- Line 57: associated or free item `Leak1`.
- Line 58: associated or free item `Leak2`.
- Line 63: associated or free item `MaybeLeak1`.
- Line 64: associated or free item `MaybeLeak2`.
- Line 72: associated or free item `foo`.
- Line 77: associated or free item `mut_foo`.
- Line 82: associated or free item `main`.
- Feature gates under test: `auto_traits`, `associated_type_defaults`, `generic_const_items`, `lang_items`, `more_maybe_bounds`, `negative_impls`, `no_core`, `rustc_attrs`.

## Control Flow
- Execution or type checking enters `main` at line 82, where the fixture instantiates the relevant obligations.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- Imports `crate::*` into the test namespace.
- Declares module `supertraits`, either inline or as a sibling fixture module.
- Declares module `assoc_type_maybe_bounds`, either inline or as a sibling fixture module.
- Declares module `methods`, either inline or as a sibling fixture module.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.

## Test/Build Signals
- Harness directive: `//@ compile-flags: -Zexperimental-default-bounds`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 3 total.
- Diagnostic sample: `Line 50: the trait bound `NonLeakS: Leak` is not satisfied`.
- Diagnostic sample: `Line 59: the trait bound `NonLeakS: Leak` is not satisfied`.
- Diagnostic sample: `Line 78: `&mut Self` cannot be used as the type of `self` without the `arbitrary_self_types``.
