# Research: sources/rust/tests/run-make/extern-flag-rename-transitive/rmake.rs

## Purpose
This is the run-make orchestration script for the `extern-flag-rename-transitive` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the extern flag rename transitive scenario rather than defining the scenario payload itself. The file has 16 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::{rust_lib_name, rustc};`; `fn main() {`; `rustc().input("foo.rs").run();`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `target` to build, run, and inspect artifacts. Observed outcomes include contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{rust_lib_name, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `bar.rs`, `baz.rs`, `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: contains explicit checking logic; runs a produced binary.
