# Research: sources/rust/tests/run-make/linker-warning/rmake.rs

## Purpose
This is the run-make orchestration script for the `linker-warning` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the linker warning scenario rather than defining the scenario payload itself. The file has 121 lines and participates in dynamic-library output. Initial content cues: `use run_make_support::{Rustc, diff, regex, rustc};`; `fn run_rustc() -> Rustc {`; `let mut rustc = rustc();`

## Important APIs/Data Structures
- function `run_rustc`
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support`, `cc`, `diff`, `target` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; checks stderr text; checks stderr does not contain a forbidden fragment; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{Rustc, diff, regex, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `cc`
- run-make helper/tool `diff`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `bar.rs`, `deny-linker-lint.txt`, `deny-warnings.txt`, `fake-linker.rs`, `foo.rs`, `main.rs`, `short-error.txt`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. diagnostic assertions can be brittle if wording, spans, or JSON formatting changes.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; checks stderr text; checks stderr does not contain a forbidden fragment; runs a produced binary.
