# Research: sources/rust/tests/run-make/lto-no-link-whole-rlib/foo.c

## Purpose
This C fixture belongs to the `lto-no-link-whole-rlib` run-make test and supplies the native side of the lto no link whole rlib scenario for compilation, linking, or ABI interaction with Rust. The file has 3 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `int foo() {`; `return 1;`; `}`

## Important APIs/Data Structures
- C function/prototype `foo`

## Control Flow
The file contributes native functions or symbols that are linked into the rmake-produced artifact.

## Dependencies
- No explicit imports/includes/tool-helper names were detected in this file. Its dependencies are implicit through the sibling run-make workflow.

## Integration Points
Listed sibling integration files: `bar.c`, `lib1.rs`, `lib2.rs`, `main.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
