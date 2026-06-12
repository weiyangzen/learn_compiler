# Research: sources/rust/tests/run-make/glibc-staticlib-args/program.c

## Purpose
This C fixture belongs to the `glibc-staticlib-args` run-make test and supplies the native side of the glibc staticlib args scenario for compilation, linking, or ABI interaction with Rust. The file has 6 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `void args_check();`; `int main() {`; `args_check();`

## Important APIs/Data Structures
- C function/prototype `args_check`
- C function/prototype `main`

## Control Flow
Native execution starts at `main` when this file is linked as the executable entry point.

## Dependencies
- No explicit imports/includes/tool-helper names were detected in this file. Its dependencies are implicit through the sibling run-make workflow.

## Integration Points
Listed sibling integration files: `library.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
