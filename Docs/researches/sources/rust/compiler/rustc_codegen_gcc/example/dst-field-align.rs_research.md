# Research: sources/rust/compiler/rustc_codegen_gcc/example/dst-field-align.rs

## Purpose

`dst-field-align.rs` validates layout and access for dynamically sized fields, especially field alignment and nested DST coercions.

## Important APIs and Data Structures

- `Foo<T: ?Sized>` has a sized `u16` prefix followed by a potentially unsized field.
- `Baz<T: ?Sized>` tests a zero-offset DST field.
- `HasDrop<T: ?Sized>` combines a boxed field and DST data to exercise drop flags.
- `Bar` is implemented for `usize` and used as a trait object.

## Control Flow

`main()` constructs sized values, coerces references to DST forms, reads fields through trait-object and slice metadata, compares raw field pointers before and after coercion, destructures DST references, and checks that drop-related layout does not disturb data access.

## Dependencies

The file depends on the standard library, `Box`, trait object unsizing, slice unsizing, and runtime assertions.

## Integration Points

The build-system `std_tests` runner compiles and runs this example. It targets backend layout code for unsized fields, fat pointers, field offsets, and drop flag interactions.

## Risks

Incorrect DST layout can produce pointer mismatches, misaligned loads, wrong metadata propagation, or invalid drop behavior. The raw pointer comparison is intentionally sensitive to backend field-offset mistakes.

## Test and Build Signals

Signals include successful native execution with all assertions passing, especially pointer equality for `Foo<usize>` versus `Foo<dyn Bar>` field access and slice coercion checks in `HasDrop`.
