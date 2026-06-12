# Research: sources/rust/tests/run-make/dirty-incr-due-to-hard-link/rmake.rs

## Purpose
This is the run-make orchestration script for the `dirty-incr-due-to-hard-link` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the dirty incr due to hard link scenario rather than defining the scenario payload itself. The file has 32 lines and touches incremental compilation state. Initial content cues: `use run_make_support::{run, rustc};`; `fn main() {`; `let mk_rustc = || {`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{run, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`

## Integration Points
Listed sibling integration files: `test.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. incremental compilation tests depend on stable cache paths, file timestamps, and dependency graph invalidation.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; runs a produced binary.
