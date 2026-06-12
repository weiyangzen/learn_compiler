# Research: sources/rust/tests/run-make/emit-path-unhashed/rmake.rs

## Purpose
This is the run-make orchestration script for the `emit-path-unhashed` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the emit path unhashed scenario rather than defining the scenario payload itself. The file has 36 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::{diff, rfs, rustc};`; `fn main() {`; `rfs::create_dir("emit");`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support`, `diff`, `target` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{diff, rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `diff`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. emitted artifacts are sensitive to output flavor names, stdout/stderr routing, and temporary output handling. metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; contains explicit checking logic; runs a produced binary.
