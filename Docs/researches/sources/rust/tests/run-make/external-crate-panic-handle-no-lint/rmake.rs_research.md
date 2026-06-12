# Research: sources/rust/tests/run-make/external-crate-panic-handle-no-lint/rmake.rs

## Purpose
This is the run-make orchestration script for the `external-crate-panic-handle-no-lint` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the external crate panic handle no lint scenario rather than defining the scenario payload itself. The file has 12 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::rustc;`; `fn main() {`; `rustc().input("panic.rs").run();`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support` to build, run, and inspect artifacts. Observed outcomes include runs a produced binary.

## Dependencies
- Rust `use run_make_support::rustc`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`

## Integration Points
Listed sibling integration files: `app.rs`, `panic.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. emitted artifacts are sensitive to output flavor names, stdout/stderr routing, and temporary output handling.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: runs a produced binary.
