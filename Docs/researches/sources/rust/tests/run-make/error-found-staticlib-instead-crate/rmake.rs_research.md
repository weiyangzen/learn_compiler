# Research: sources/rust/tests/run-make/error-found-staticlib-instead-crate/rmake.rs

## Purpose
This is the run-make orchestration script for the `error-found-staticlib-instead-crate` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the error found staticlib instead crate scenario rather than defining the scenario payload itself. The file has 13 lines and participates in static-library output. Initial content cues: `use run_make_support::rustc;`; `fn main() {`; `rustc().input("foo.rs").crate_type("staticlib").run();`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support`, `target` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; checks stderr text; runs a produced binary.

## Dependencies
- Rust `use run_make_support::rustc`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `bar.rs`, `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
diagnostic assertions can be brittle if wording, spans, or JSON formatting changes.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; checks stderr text; runs a produced binary.
