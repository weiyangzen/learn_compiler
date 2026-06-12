# Research: sources/rustc_codegen_gcc/example/track-caller-attribute.rs

## Purpose
This run-pass example validates `#[track_caller]` and `Location::caller()` behavior under the GCC backend.

## Important APIs/Data Structures
It uses `std::panic::Location`, `tracked()` with `#[track_caller]`, `nested_intrinsic()`, and `nested_tracked()`.

## Control Flow
`main` checks the file, line, and column returned by direct `Location::caller`, by calling the tracked function, by calling an untracked nested function, and by calling a nested function that forwards to a tracked function.

## Dependencies
It depends on std panic location support and compiler-generated caller-location metadata.

## Integration Points
`std_tests` compiles and runs it as `track-caller-attribute`, forwarding `TEST_FLAGS` when present. It validates metadata emission and call ABI handling for hidden caller-location arguments.

## Risks
The test is line-number sensitive, so source edits above assertions require expected values to be updated. Backend issues may appear as wrong column/line metadata even if the program otherwise runs.

## Test/Build Signals
All file/line/column assertions must pass. Failures isolate regressions in track-caller metadata propagation.
