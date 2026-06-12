# Research: sources/rust/tests/run-make/doctests-junit/rmake.rs

## Purpose
This is the run-make orchestration script for the `doctests-junit` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the doctests junit scenario rather than defining the scenario payload itself. The file has 45 lines and touches dependency-file output, touches rustdoc or doctest behavior. Initial content cues: `use std::path::Path;`; `use run_make_support::{cwd, diff, python_command, rustc, rustdoc};`; `fn main() {`

## Important APIs/Data Structures
- function `main`
- function `run_doctests`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `rustdoc`, `diff` to build, run, and inspect artifacts. Observed outcomes include drives rustdoc/doctest behavior; expects compilation to fail; runs a produced binary.

## Dependencies
- Rust `use std::path::Path`
- Rust `use run_make_support::{cwd, diff, python_command, rustc, rustdoc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `rustdoc`
- run-make helper/tool `diff`

## Integration Points
Listed sibling integration files: `doctest.rs`, `validate_junit.py`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
doctest behavior depends on rustdoc harness construction, temporary directories, and output format stability. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: drives rustdoc/doctest behavior; expects compilation to fail; runs a produced binary.
