# Research: sources/rust/tests/run-make/llvm-location-discriminator-limit-dummy-span/main.rs

## Purpose
This Rust binary entry point belongs to the `llvm-location-discriminator-limit-dummy-span` run-make test and supplies Rust code used to exercise the llvm location discriminator limit dummy span behavior under the local rmake script. The file has 3 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `fn main() {`; `other::big_function();`; `}`

## Important APIs/Data Structures
- function `main`

## Control Flow
When compiled as a binary, execution starts at `main`.

## Dependencies
- No explicit imports/includes/tool-helper names were detected in this file. Its dependencies are implicit through the sibling run-make workflow.

## Integration Points
Listed sibling integration files: `other.rs`, `proc.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
