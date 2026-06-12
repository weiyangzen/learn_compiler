# Research: sources/rust/tests/ui/traits/default_auto_traits/maybe-bounds-in-dyn-traits.rs
## Purpose
This Rust UI test exercises default auto trait bounds, dyn trait/object behavior in `sources/rust/tests/ui/traits/default_auto_traits/maybe-bounds-in-dyn-traits.rs`. Its expected harness mode is compile-fail diagnostics, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. It enables unstable compiler surface area through feature gates such as `auto_traits`, `lang_items`, `more_maybe_bounds`, `negative_impls`, `no_core`, `rustc_attrs`. The inline `//~` annotations define the diagnostics that must remain stable. An in-file comment frames the scenario as: Omit `T: ?Leak` and `U: ?Leak`.

## Important APIs/Data Structures
- Line 16: `trait PointeeSized`.
- Line 19: `trait MetaSized`.
- Line 22: `trait Sized`.
- Line 25: `trait Copy`.
- Line 29: `trait Receiver`.
- Line 34: `trait Unsize`.
- Line 37: `trait CoerceUnsized`.
- Line 43: `trait DispatchFromDyn`.
- Line 49: `trait Leak`.
- Line 51: `struct NonLeakS`.
- Line 53: `struct LeakS`.
- Line 55: `fn bounds_check`.
- Line 56: `trait LeakTr`.
- Line 58: `trait MaybeLeakTr`.
- Line 66: `trait bound`.
- Line 76: `fn dyn_compat_check`.
- Line 77: `trait DynCompatCheck1`.
- Line 78: `fn foo`.
- 7 additional named declarations are present in the source.
- Line 26: `impl <'a, T: ?Sized> Copy for &'a T`.
- Line 30: `impl <T: ?Sized + ?Leak> Receiver for &T`.
- Line 31: `impl <T: ?Sized + ?Leak> Receiver for &mut T`.
- Line 38: `impl <'a, 'b: 'a, T: ?Sized + ?Leak + Unsize<U>, U: ?Sized + ?Leak> CoerceUnsized<&'a U> for &'b T`.
- Line 40: `impl <'a, 'b: 'a, T: ?Sized + Unsize<U>, U: ?Sized> CoerceUnsized<&'a mut U> for &'b mut T`.
- Line 44: `impl <'a, T: ?Sized + ?Leak + Unsize<U>, U: ?Sized + ?Leak> DispatchFromDyn<&'a U> for &'a T`.
- Line 46: `impl <'a, T: ?Sized + Unsize<U>, U: ?Sized> DispatchFromDyn<&'a mut U> for &'a mut T`.
- Line 52: `impl !Leak for NonLeakS`.
- Line 60: `impl MaybeLeakTr for NonLeakS`.
- Line 62: `impl LeakTr for LeakS`.
- Line 63: `impl MaybeLeakTr for LeakS`.
- Line 85: `impl DynCompatCheck1 for NonLeakS`.
- 1 additional impl headers are present in the source.
- Line 55: associated or free item `bounds_check`.
- Line 76: associated or free item `dyn_compat_check`.
- Line 78: associated or free item `foo`.
- Line 82: associated or free item `mut_foo`.
- Line 94: associated or free item `args_check`.
- Line 103: associated or free item `main`.
- Feature gates under test: `auto_traits`, `lang_items`, `more_maybe_bounds`, `negative_impls`, `no_core`, `rustc_attrs`.

## Control Flow
- Execution or type checking enters `main` at line 103, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- Compilation is expected to stop at annotated diagnostic points while still avoiding ICEs or unrelated secondary errors.

## Dependencies
- No explicit imports, external crates, modules, or auxiliary-build directives were detected; dependencies are the compiler prelude/core/std selected by the harness.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.
- The test depends on unstable feature gates; feature renames, stabilization, or removal can invalidate both syntax and expected diagnostics.
- Because the file intentionally contains errors, changes in recovery can add or remove secondary diagnostics.
- Object-safety and dyn coercion tests can be affected by vtable layout, unsizing, and receiver adjustment changes.

## Test/Build Signals
- Harness directive: `//@ compile-flags: -Zexperimental-default-bounds`.
- Inferred test mode: `compile-fail diagnostics`.
- Expected diagnostic annotations: 4 total.
- Diagnostic sample: `Line 66: the trait bound `NonLeakS: bounds_check::LeakTr` is not satisfied`.
- Diagnostic sample: `Line 91: the trait `DynCompatCheck2` is not dyn compatible`.
- Diagnostic sample: `Line 99: trait takes 0 generic arguments but 1 generic argument was supplied`.
- Diagnostic sample: `Line 100: associated type `Undefined` not found for `Leak``.
