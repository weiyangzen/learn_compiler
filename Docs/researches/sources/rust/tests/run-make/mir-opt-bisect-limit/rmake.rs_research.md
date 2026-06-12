# Research: sources/rust/tests/run-make/mir-opt-bisect-limit/rmake.rs

## Purpose
This is the run-make orchestration script for the `mir-opt-bisect-limit` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the mir opt bisect limit scenario rather than defining the scenario payload itself. The file has 119 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use std::path::Path;`; `use run_make_support::{CompletedProcess, rfs, rustc};`; `struct Case {`

## Important APIs/Data Structures
- function `main`
- function `compile_case`
- function `assert_expected_count`
- function `has_inline_dump_file`
- function `bisect_line_counts`
- struct `Case`
- enum `ExpectedCount`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `cmd` to build, run, and inspect artifacts. Observed outcomes include compares an observed value with an expected value; uses an assertion in the orchestration or test body; runs a produced binary.

## Dependencies
- Rust `use std::path::Path`
- Rust `use run_make_support::{CompletedProcess, rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `cmd`

## Integration Points
Listed sibling integration files: `main.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: compares an observed value with an expected value; uses an assertion in the orchestration or test body; runs a produced binary.
