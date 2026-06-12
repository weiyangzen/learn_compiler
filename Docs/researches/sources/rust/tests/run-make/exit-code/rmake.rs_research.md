# Research: sources/rust/tests/run-make/exit-code/rmake.rs

## Purpose
This is the run-make orchestration script for the `exit-code` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the exit code scenario rather than defining the scenario payload itself. The file has 28 lines and touches rustdoc or doctest behavior. Initial content cues: `use run_make_support::{rustc, rustdoc};`; `fn main() {`; `rustc().arg("success.rs").run();`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support`, `rustdoc` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; drives rustdoc/doctest behavior; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{rustc, rustdoc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `rustdoc`

## Integration Points
Listed sibling integration files: `compile-error.rs`, `lint-failure.rs`, `success.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
negative tests must distinguish the intended diagnostic from unrelated filesystem or loader failures.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; drives rustdoc/doctest behavior; runs a produced binary.
