# Research: sources/rust/tests/run-make/dep-info/rmake.rs

## Purpose
This is the run-make orchestration script for the `dep-info` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the dep info scenario rather than defining the scenario payload itself. The file has 39 lines and touches dependency-file output. Initial content cues: `use run_make_support::{rfs, rustc};`; `fn main() {`; `rustc().input("erroneous.rs").emit("dep-info").run();`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `target` to build, run, and inspect artifacts. Observed outcomes include contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `bar.rs`, `erroneous.rs`, `foo foo.rs`, `foo.rs`, `lib.rs`, `lib2.rs`, `lib_foofoo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
dependency output is path-sensitive, especially with escaped spaces, generated files, and error paths. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. emitted artifacts are sensitive to output flavor names, stdout/stderr routing, and temporary output handling.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: contains explicit checking logic; runs a produced binary.
