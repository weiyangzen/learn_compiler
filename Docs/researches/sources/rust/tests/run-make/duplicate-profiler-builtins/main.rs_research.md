# Research: sources/rust/tests/run-make/duplicate-profiler-builtins/main.rs

## Purpose
This Rust binary entry point belongs to the `duplicate-profiler-builtins` run-make test and supplies Rust code used to exercise the duplicate profiler builtins behavior under the local rmake script. The file has 4 lines and participates in dynamic-library output. Initial content cues: `fn main() {`; `dylib_a::something();`; `dylib_b::something_else();`

## Important APIs/Data Structures
- function `main`

## Control Flow
When compiled as a binary, execution starts at `main`.

## Dependencies
- No explicit imports/includes/tool-helper names were detected in this file. Its dependencies are implicit through the sibling run-make workflow.

## Integration Points
Listed sibling integration files: `dylib_a.rs`, `dylib_b.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
