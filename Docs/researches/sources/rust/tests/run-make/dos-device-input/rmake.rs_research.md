# Research: sources/rust/tests/run-make/dos-device-input/rmake.rs

## Purpose
This is the run-make orchestration script for the `dos-device-input` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the dos device input scenario rather than defining the scenario payload itself. The file has 11 lines and participates in static-library output. Initial content cues: `use run_make_support::{path, rustc, static_lib_name};`; `fn main() {`; `rustc().input(r"\\.\NUL").crate_type("staticlib").run();`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `static_lib_name` to build, run, and inspect artifacts. Observed outcomes include uses an assertion in the orchestration or test body; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{path, rustc, static_lib_name}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `static_lib_name`

## Integration Points
No other listed files share this directory in this work item. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: uses an assertion in the orchestration or test body; runs a produced binary.
