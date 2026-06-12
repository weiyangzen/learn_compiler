# Research: sources/rust/tests/run-make/extra-filename-with-temp-outputs/rmake.rs

## Purpose
This is the run-make orchestration script for the `extra-filename-with-temp-outputs` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the extra filename with temp outputs scenario rather than defining the scenario payload itself. The file has 21 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::{bin_name, cwd, has_prefix, has_suffix, rfs, rustc, shallow_find_files};`; `fn main() {`; `rustc().extra_filename("bar").input("foo.rs").arg("-Csave-temps").run();`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `bin_name` to build, run, and inspect artifacts. Observed outcomes include contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{bin_name, cwd, has_prefix, has_suffix, rfs, rustc, shallow_find_files}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `bin_name`

## Integration Points
Listed sibling integration files: `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: contains explicit checking logic; runs a produced binary.
