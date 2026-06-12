# Research: sources/rust/tests/run-make/foreign-double-unwind/rmake.rs

## Purpose
This is the run-make orchestration script for the `foreign-double-unwind` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the foreign double unwind scenario rather than defining the scenario payload itself. The file has 21 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::{build_native_static_lib_cxx, run_fail, rustc};`; `fn main() {`; `build_native_static_lib_cxx("foo");`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; checks stdout does not contain a forbidden fragment; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{build_native_static_lib_cxx, run_fail, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`

## Integration Points
Listed sibling integration files: `foo.cpp`, `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; checks stdout does not contain a forbidden fragment; contains explicit checking logic; runs a produced binary.
