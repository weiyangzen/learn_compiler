# Research: sources/rust/tests/run-make/metadata-dep-info/rmake.rs

## Purpose
This is the run-make orchestration script for the `metadata-dep-info` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the metadata dep info scenario rather than defining the scenario payload itself. The file has 22 lines and touches dependency-file output. Initial content cues: `use run_make_support::{diff, rustc};`; `fn main() {`; `rustc()`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `diff`, `target` to build, run, and inspect artifacts. Observed outcomes include contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{diff, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `diff`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `dash-separated.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
dependency output is path-sensitive, especially with escaped spaces, generated files, and error paths. emitted artifacts are sensitive to output flavor names, stdout/stderr routing, and temporary output handling. metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: contains explicit checking logic; runs a produced binary.
