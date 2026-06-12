# Research: sources/rust/tests/run-make/emit-named-files/rmake.rs

## Purpose
This is the run-make orchestration script for the `emit-named-files` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the emit named files scenario rather than defining the scenario payload itself. The file has 25 lines and touches dependency-file output. Initial content cues: `use std::path::Path;`; `use run_make_support::{rfs, rustc};`; `fn emit_and_check(out_dir: &Path, out_file: &str, format: &str) {`

## Important APIs/Data Structures
- function `emit_and_check`
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `target` to build, run, and inspect artifacts. Observed outcomes include uses an assertion in the orchestration or test body; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use std::path::Path`
- Rust `use run_make_support::{rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
dependency output is path-sensitive, especially with escaped spaces, generated files, and error paths. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. emitted artifacts are sensitive to output flavor names, stdout/stderr routing, and temporary output handling. metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: uses an assertion in the orchestration or test body; contains explicit checking logic; runs a produced binary.
