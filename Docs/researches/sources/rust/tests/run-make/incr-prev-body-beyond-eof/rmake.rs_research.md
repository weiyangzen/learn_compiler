# Research: sources/rust/tests/run-make/incr-prev-body-beyond-eof/rmake.rs

## Purpose
This is the run-make orchestration script for the `incr-prev-body-beyond-eof` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the incr prev body beyond eof scenario rather than defining the scenario payload itself. The file has 21 lines and touches incremental compilation state. Initial content cues: `use run_make_support::{rfs, rustc};`; `fn main() {`; `rfs::create_dir("src");`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support` to build, run, and inspect artifacts. Observed outcomes include runs a produced binary.

## Dependencies
- Rust `use run_make_support::{rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`

## Integration Points
Listed sibling integration files: `a.rs`, `b.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
incremental compilation tests depend on stable cache paths, file timestamps, and dependency graph invalidation.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: runs a produced binary.
