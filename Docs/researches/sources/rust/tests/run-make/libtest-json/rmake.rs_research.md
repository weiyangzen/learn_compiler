# Research: sources/rust/tests/run-make/libtest-json/rmake.rs

## Purpose
This is the run-make orchestration script for the `libtest-json` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the libtest json scenario rather than defining the scenario payload itself. The file has 43 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::{cmd, diff, rustc, serde_json};`; `fn main() {`; `rustc().arg("--test").input("f.rs").run();`

## Important APIs/Data Structures
- function `main`
- function `run_tests`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support`, `diff`, `cmd` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{cmd, diff, rustc, serde_json}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `diff`
- run-make helper/tool `cmd`

## Integration Points
Listed sibling integration files: `f.rs`, `output-default.json`, `output-stdout-success.json`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; runs a produced binary.
