# Research: sources/rust/tests/run-make/interdependent-c-libraries/bar.c

## Purpose
This C fixture belongs to the `interdependent-c-libraries` run-make test and supplies the native side of the interdependent c libraries scenario for compilation, linking, or ABI interaction with Rust. The file has 3 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `void foo();`; `void bar() { foo(); }`

## Important APIs/Data Structures
- C function/prototype `foo`
- C function/prototype `bar`

## Control Flow
The file contributes native functions or symbols that are linked into the rmake-produced artifact.

## Dependencies
- No explicit imports/includes/tool-helper names were detected in this file. Its dependencies are implicit through the sibling run-make workflow.

## Integration Points
Listed sibling integration files: `bar.rs`, `foo.c`, `foo.rs`, `main.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
