# Research: sources/rust/tests/run-make/doctests-compilation-time-info/rmake.rs

## Purpose
This is the run-make orchestration script for the `doctests-compilation-time-info` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the doctests compilation time info scenario rather than defining the scenario payload itself. The file has 119 lines and touches rustdoc or doctest behavior. Initial content cues: `use run_make_support::rfs::write;`; `use run_make_support::{cwd, rustdoc};`; `fn assert_presence_of_compilation_time_report(`

## Important APIs/Data Structures
- function `assert_presence_of_compilation_time_report`
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `run`, `run_fail`, `run_make_support`, `rustdoc`, `cmd` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; compares an observed value with an expected value; drives rustdoc/doctest behavior; expects compilation to fail; runs a produced binary.

## Dependencies
- Rust `use run_make_support::rfs::write`
- Rust `use run_make_support::{cwd, rustdoc}`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `rustdoc`
- run-make helper/tool `cmd`

## Integration Points
No other listed files share this directory in this work item. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
doctest behavior depends on rustdoc harness construction, temporary directories, and output format stability.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; compares an observed value with an expected value; drives rustdoc/doctest behavior; expects compilation to fail; runs a produced binary.
