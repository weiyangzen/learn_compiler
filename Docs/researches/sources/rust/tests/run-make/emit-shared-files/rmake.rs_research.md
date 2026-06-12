# Research: sources/rust/tests/run-make/emit-shared-files/rmake.rs

## Purpose
This is the run-make orchestration script for the `emit-shared-files` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the emit shared files scenario rather than defining the scenario payload itself. The file has 104 lines and touches rustdoc or doctest behavior. Initial content cues: `use run_make_support::{has_extension, has_prefix, path, rustdoc, shallow_find_files};`; `fn main() {`; `rustdoc()`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `run`, `run_make_support`, `rustdoc`, `target` to build, run, and inspect artifacts. Observed outcomes include compares an observed value with an expected value; uses an assertion in the orchestration or test body; drives rustdoc/doctest behavior; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{has_extension, has_prefix, path, rustdoc, shallow_find_files}`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `rustdoc`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `x.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
emitted artifacts are sensitive to output flavor names, stdout/stderr routing, and temporary output handling.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: compares an observed value with an expected value; uses an assertion in the orchestration or test body; drives rustdoc/doctest behavior; contains explicit checking logic; runs a produced binary.
