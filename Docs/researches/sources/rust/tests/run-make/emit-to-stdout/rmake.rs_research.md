# Research: sources/rust/tests/run-make/emit-to-stdout/rmake.rs

## Purpose
This is the run-make orchestration script for the `emit-to-stdout` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the emit to stdout scenario rather than defining the scenario payload itself. The file has 74 lines and touches dependency-file output. Initial content cues: `use std::fs::File;`; `use run_make_support::{diff, run_in_tmpdir, rustc};`; `fn run_diff(name: &str, file_args: &[&str]) {`

## Important APIs/Data Structures
- function `run_diff`
- function `run_terminal_err_diff`
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support`, `diff`, `target` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; runs a produced binary.

## Dependencies
- Rust `use std::fs::File`
- Rust `use run_make_support::{diff, run_in_tmpdir, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `diff`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `test.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
dependency output is path-sensitive, especially with escaped spaces, generated files, and error paths. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. emitted artifacts are sensitive to output flavor names, stdout/stderr routing, and temporary output handling. metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; runs a produced binary.
