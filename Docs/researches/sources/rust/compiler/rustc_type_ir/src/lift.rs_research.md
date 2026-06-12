# Research: sources/rust/compiler/rustc_type_ir/src/lift.rs

## Purpose

`lift.rs` defines the `Lift<I>` trait for converting values tied to one interner lifetime/context into values tied to another interner, usually by re-interning or verifying membership in the target context.

## Important APIs/Data Structures

- `Lift<I>` has associated type `Lifted` and method `lift_to_interner(self, cx: I)`.
- The trait is intentionally `Debug`-bounded for both source and lifted values to support diagnostics around failed lifting.

## Control Flow

The file only defines the trait. Implementations elsewhere perform the actual structural lift, often through derive macros or manual implementations for cases such as `OutlivesPredicate`.

## Dependencies

Only the standard formatting trait is required directly. The documentation references interned type values such as `Ty` and `GenericArgsRef`, but those are not imported here.

## Integration Points

Many type-IR structures derive or implement `Lift_Generic`, allowing values to be moved into a target interner. This is important for arena/interned values that may be equivalent structurally but must be owned by or known to a specific type context.

## Risks

Incorrect lifting can mix interners or accept values not allocated in the target context. The documentation notes that current lifting may need to compare components even for interned values, and can panic if the value is not part of the provided context.

## Test/Build Signals

Signals include interner migration/lifting tests, derived `Lift_Generic` compile coverage, and panic-path tests or debug assertions for lifting values from the wrong context.
