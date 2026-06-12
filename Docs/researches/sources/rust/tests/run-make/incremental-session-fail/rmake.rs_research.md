# Research: sources/rust/tests/run-make/incremental-session-fail/rmake.rs

## Purpose
This is the run-make orchestration script for the `incremental-session-fail` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the incremental session fail scenario rather than defining the scenario payload itself. The file has 15 lines and touches incremental compilation state. Initial content cues: `use run_make_support::{rfs, rustc};`; `fn main() {`; `rfs::create_file("session");`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run_fail`, `run_make_support` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; checks stderr text; checks stderr does not contain a forbidden fragment; contains explicit checking logic.

## Dependencies
- Rust `use run_make_support::{rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`

## Integration Points
Listed sibling integration files: `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
incremental compilation tests depend on stable cache paths, file timestamps, and dependency graph invalidation. diagnostic assertions can be brittle if wording, spans, or JSON formatting changes.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; checks stderr text; checks stderr does not contain a forbidden fragment; contains explicit checking logic.
