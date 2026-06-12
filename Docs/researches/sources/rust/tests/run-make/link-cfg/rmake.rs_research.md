# Research: sources/rust/tests/run-make/link-cfg/rmake.rs

## Purpose
This is the run-make orchestration script for the `link-cfg` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the link cfg scenario rather than defining the scenario payload itself. The file has 44 lines and participates in static-library output, participates in dynamic-library output. Initial content cues: `use run_make_support::{bare_rustc, build_native_dynamic_lib, build_native_static_lib, run, rustc};`; `fn main() {`; `build_native_dynamic_lib("return1");`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `target` to build, run, and inspect artifacts. Observed outcomes include checks stdout text; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{bare_rustc, build_native_dynamic_lib, build_native_static_lib, run, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `dep-with-staticlib.rs`, `dep.rs`, `no-deps.rs`, `return1.c`, `return2.c`, `return3.c`, `with-deps.rs`, `with-staticlib-deps.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: checks stdout text; runs a produced binary.
