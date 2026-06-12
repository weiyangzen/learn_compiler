# Research: sources/rust/tests/run-make/link-dedup/rmake.rs

## Purpose
This is the run-make orchestration script for the `link-dedup` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the link dedup scenario rather than defining the scenario payload itself. The file has 45 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use std::fmt::Write;`; `use run_make_support::{is_windows_msvc, rustc, target};`; `fn main() {`

## Important APIs/Data Structures
- function `main`
- function `needle_from_libs`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support`, `target` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; checks stdout text; checks stderr does not contain a forbidden fragment; checks stdout does not contain a forbidden fragment; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use std::fmt::Write`
- Rust `use run_make_support::{is_windows_msvc, rustc, target}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `depa.rs`, `depb.rs`, `depc.rs`, `empty.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. diagnostic assertions can be brittle if wording, spans, or JSON formatting changes.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; checks stdout text; checks stderr does not contain a forbidden fragment; checks stdout does not contain a forbidden fragment; contains explicit checking logic; runs a produced binary.
