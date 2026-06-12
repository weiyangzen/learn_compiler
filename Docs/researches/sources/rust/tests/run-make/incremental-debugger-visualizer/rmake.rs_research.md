# Research: sources/rust/tests/run-make/incremental-debugger-visualizer/rmake.rs

## Purpose
This is the run-make orchestration script for the `incremental-debugger-visualizer` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the incremental debugger visualizer scenario rather than defining the scenario payload itself. The file has 57 lines and touches incremental compilation state. Initial content cues: `use run_make_support::{invalid_utf8_contains, invalid_utf8_not_contains, rfs, rustc};`; `fn main() {`; `rfs::create_file("foo.py");`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `target` to build, run, and inspect artifacts. Observed outcomes include contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{invalid_utf8_contains, invalid_utf8_not_contains, rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
debug metadata checks can vary with platform defaults, debuginfo format, and optimization level. incremental compilation tests depend on stable cache paths, file timestamps, and dependency graph invalidation. negative tests must distinguish the intended diagnostic from unrelated filesystem or loader failures. emitted artifacts are sensitive to output flavor names, stdout/stderr routing, and temporary output handling.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: contains explicit checking logic; runs a produced binary.
