# Research: sources/rust/compiler/rustc_codegen_gcc/example/track-caller-attribute.rs

## Purpose

`track-caller-attribute.rs` validates caller-location codegen for `#[track_caller]` and `Location::caller()`.

## Important APIs and Data Structures

- `tracked()` is marked `#[track_caller]` and returns the caller location.
- `nested_intrinsic()` calls `Location::caller()` without `track_caller`.
- `nested_tracked()` calls `tracked()`.
- `main()` checks file, line, and column values.

## Control Flow

`main()` obtains a direct caller location, calls the tracked function, calls the untracked nested intrinsic, and calls a nested tracked path. It asserts exact source file, line, and column values for each case.

## Dependencies

The file depends on `std::panic::Location`, source span preservation, macro expansion of `file!()`, and backend handling of implicit caller-location arguments.

## Integration Points

`std_tests` compiles and runs this example. It is a focused regression signal for the backend's handling of track-caller ABI and debug/source location metadata.

## Risks

The assertions are line-number sensitive, so editing this file requires updating expected line values. Backend bugs can appear as wrong call-site propagation or defaulting to callee locations.

## Test and Build Signals

Signals include successful execution with exact file, line, and column assertions passing under `std_tests`.
