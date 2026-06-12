# Research: sources/rust/tests/run-make/min-global-align/rmake.rs

## Purpose
This is the run-make orchestration script for the `min-global-align` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the min global align scenario rather than defining the scenario payload itself. The file has 27 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::{assert_count_is, llvm_components_contain, rfs, rustc};`; `fn main() {`; `if llvm_components_contain("x86") {`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `target` to build, run, and inspect artifacts. Observed outcomes include inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{assert_count_is, llvm_components_contain, rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `min_global_align.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
emitted artifacts are sensitive to output flavor names, stdout/stderr routing, and temporary output handling.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.
