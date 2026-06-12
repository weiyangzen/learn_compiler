# Research: sources/rust/tests/run-make/linkage-attr-on-static/foo.c

## Purpose
This C fixture belongs to the `linkage-attr-on-static` run-make test and supplies the native side of the linkage attr on static scenario for compilation, linking, or ABI interaction with Rust. The file has 7 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#include <stdint.h>`; `extern int32_t BAZ;`; `int32_t what() {`

## Important APIs/Data Structures
- include `<stdint.h>`
- C function/prototype `what`

## Control Flow
Extern declarations bridge to functions supplied by Rust or by sibling native objects.

## Dependencies
- C/C++ include `<stdint.h>`

## Integration Points
Listed sibling integration files: `bar.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
