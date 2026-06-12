# Research: sources/rust/tests/run-make/dep-graph/rmake.rs

## Purpose
This is the run-make orchestration script for the `dep-graph` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the dep graph scenario rather than defining the scenario payload itself. The file has 18 lines and touches incremental compilation state, touches dependency-file output. Initial content cues: `use run_make_support::{path, rustc};`; `fn main() {`; `rustc()`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support` to build, run, and inspect artifacts. Observed outcomes include uses an assertion in the orchestration or test body; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{path, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`

## Integration Points
Listed sibling integration files: `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
incremental compilation tests depend on stable cache paths, file timestamps, and dependency graph invalidation.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: uses an assertion in the orchestration or test body; runs a produced binary.
