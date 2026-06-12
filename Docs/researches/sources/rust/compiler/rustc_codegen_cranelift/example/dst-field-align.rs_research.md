# Research: sources/rust/compiler/rustc_codegen_cranelift/example/dst-field-align.rs

## Purpose

This run-pass example checks dynamically sized tail field layout, alignment, field access, destructuring, and drop-flag interactions.

## Important APIs/Data Structures

Important structures are `Foo<T: ?Sized>`, `Baz<T: ?Sized>`, `HasDrop<T: ?Sized>`, trait `Bar`, and the `Bar for usize` implementation.

## Control Flow

`main` coerces sized values to DST references, compares field pointers before and after coercion, reads nested DST fields, destructures a DST-containing struct by reference, and verifies arrays in a dropped wrapper survive unsized coercion.

## Dependencies

Dependencies are the standard library, trait objects, boxes, unsized coercions, and Rust's layout rules for tail DST fields.

## Integration Points

The test is part of `BASE_SYSROOT_SUITE` as `aot.dst_field_align`, exercising cg_clif AOT codegen with the sysroot.

## Risks

Risks include incorrect field offset calculation for DST tails, alignment mistakes, nested metadata handling, and drop glue interactions around unsized fields.

## Test/Build Signals

Signals are successful compile/run and exact pointer/value assertions passing in the base sysroot test suite.
