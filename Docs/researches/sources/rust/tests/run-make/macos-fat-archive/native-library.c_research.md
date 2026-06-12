# Research: sources/rust/tests/run-make/macos-fat-archive/native-library.c

## Purpose
This C fixture belongs to the `macos-fat-archive` run-make test and supplies the native side of the macos fat archive scenario for compilation, linking, or ABI interaction with Rust. The file has 1 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `void native_func() {}`

## Important APIs/Data Structures
- C function/prototype `native_func`

## Control Flow
The file contributes native functions or symbols that are linked into the rmake-produced artifact.

## Dependencies
- No explicit imports/includes/tool-helper names were detected in this file. Its dependencies are implicit through the sibling run-make workflow.

## Integration Points
Listed sibling integration files: `lib.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
