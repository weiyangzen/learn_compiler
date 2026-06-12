# Research: sources/rust/tests/run-make/inline-always-many-cgu/rmake.rs

## Purpose
This is the run-make orchestration script for the `inline-always-many-cgu` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the inline always many cgu scenario rather than defining the scenario payload itself. The file has 18 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use std::ffi::OsStr;`; `use run_make_support::regex::Regex;`; `use run_make_support::{rfs, rustc};`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `target` to build, run, and inspect artifacts. Observed outcomes include uses an assertion in the orchestration or test body; runs a produced binary.

## Dependencies
- Rust `use std::ffi::OsStr`
- Rust `use run_make_support::regex::Regex`
- Rust `use run_make_support::{rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
emitted artifacts are sensitive to output flavor names, stdout/stderr routing, and temporary output handling.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: uses an assertion in the orchestration or test body; runs a produced binary.
