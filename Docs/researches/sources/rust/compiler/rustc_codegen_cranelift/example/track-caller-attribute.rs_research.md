# Research: sources/rust/compiler/rustc_codegen_cranelift/example/track-caller-attribute.rs

## Purpose

This run-pass example validates `#[track_caller]` and `Location::caller()` behavior under direct and nested calls.

## Important APIs/Data Structures

Important APIs are `std::panic::Location`, tracked function `tracked`, untracked `nested_intrinsic`, wrapper `nested_tracked`, and assertions on file, line, and column.

## Control Flow

`main` captures caller locations from direct intrinsic use, a direct tracked call, an untracked nested call, and a tracked nested call, then verifies exact source positions.

## Dependencies

Dependencies are the standard library panic location machinery, `#[track_caller]` ABI propagation, and stable source line/column positions in this file.

## Integration Points

It is included in `BASE_SYSROOT_SUITE` as `aot.track-caller-attribute`, testing caller-location lowering and metadata propagation.

## Risks

Risks include fragile line/column assertions when editing the file, incorrect extra argument passing for tracked functions, and differences in source mapping under remapping.

## Test/Build Signals

Signals are successful AOT compile/run with exact file/line/column assertions passing.
