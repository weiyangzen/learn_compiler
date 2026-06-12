# Research: sources/rust/tests/run-make/linkage-attr-framework/rmake.rs

## Purpose
This is the run-make orchestration script for the `linkage-attr-framework` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the linkage attr framework scenario rather than defining the scenario payload itself. The file has 26 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::{Rustc, run, rustc};`; `fn compile(cfg: &str) -> Rustc {`; `let mut rustc = rustc();`

## Important APIs/Data Structures
- function `compile`
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; checks stderr text; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{Rustc, run, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`

## Integration Points
Listed sibling integration files: `main.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. diagnostic assertions can be brittle if wording, spans, or JSON formatting changes.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; checks stderr text; runs a produced binary.
