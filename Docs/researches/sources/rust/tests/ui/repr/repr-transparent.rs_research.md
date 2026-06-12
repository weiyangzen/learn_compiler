# Research: sources/rust/tests/ui/repr/repr-transparent.rs

## Purpose
This negative UI test covers representation attribute checking for `repr transparent`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `NoFields`, struct `ContainsOnlyZst`, struct `ContainsOnlyZstArray`, struct `ContainsMultipleZst`, const/static `i32`, struct `ContainsZstAndNonZst`, struct `MultipleNonZst`, trait `Mirror`, type `It`, struct `StructWithProjection`, struct `NontrivialAlignZst`, struct `ZstAlign32`, struct `GenericAlign`, struct `WrapsZstWithAlignment`, enum `Void`, enum `FieldlessEnum`, enum `UnitFieldEnum`, enum `TooManyFieldsEnum`. Main semantic features: associated types/projections, array repeat expressions, representation attributes, name resolution and imports. The source is small and purpose-built: 93 physical lines, 69 nonblank lines, 21 attribute/directive-style Rust attribute lines, and 11 inline diagnostic marker lines. Representative code fragments: `#![feature(transparent_unions)]`; `use std::marker::PhantomData;`; `#[repr(transparent)]`; `struct NoFields;`; `#[repr(transparent)]`; `struct ContainsOnlyZst(());`.

## Control Flow
The file uses `main` as the primary test entry point. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `use std::marker::PhantomData`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/repr-transparent.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 6 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![feature(transparent_unions)]; #[repr(transparent)]; #[repr(align(32))]; #[repr(transparent)] //~ ERROR unsupported representation for zero-variant enum. Expected diagnostics include: `ERROR needs at most one field with non-trivial size or alignment`; `ERROR unsupported representation for zero-variant enum`; `ERROR transparent enum needs exactly one variant, but has 0`; `ERROR transparent enum needs at most one field with non-trivial size or alignment, but has 2`; `ERROR transparent enum needs exactly one variant, but has 2`; `ERROR transparent union needs at most one field with non-trivial size or alignment, but has 2`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
