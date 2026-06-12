# Research: sources/rust/tests/run-make/issue-149402-suggest-unresolve/rmake.rs

## Purpose
This is the run-make orchestration script for the `issue-149402-suggest-unresolve` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the issue 149402 suggest unresolve scenario rather than defining the scenario payload itself. The file has 29 lines and touches dependency-file output. Initial content cues: `use run_make_support::{diff, rustc, similar};`; `fn main() {`; `let stable_like = rustc()`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support`, `diff`, `target` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; uses an assertion in the orchestration or test body; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{diff, rustc, similar}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `diff`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
diagnostic assertions can be brittle if wording, spans, or JSON formatting changes.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; uses an assertion in the orchestration or test body; runs a produced binary.
