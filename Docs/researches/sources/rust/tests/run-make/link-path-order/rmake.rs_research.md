# Research: sources/rust/tests/run-make/link-path-order/rmake.rs

## Purpose
This is the run-make orchestration script for the `link-path-order` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the link path order scenario rather than defining the scenario payload itself. The file has 33 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::{build_native_static_lib, path, rfs, run, run_fail, rustc, static_lib_name};`; `fn main() {`; `build_native_static_lib("correct");`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support`, `static_lib_name` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{build_native_static_lib, path, rfs, run, run_fail, rustc, static_lib_name}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `static_lib_name`

## Integration Points
Listed sibling integration files: `correct.c`, `main.rs`, `wrong.c`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; runs a produced binary.
