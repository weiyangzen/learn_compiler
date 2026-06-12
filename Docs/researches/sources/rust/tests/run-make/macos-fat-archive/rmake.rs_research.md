# Research: sources/rust/tests/run-make/macos-fat-archive/rmake.rs

## Purpose
This is the run-make orchestration script for the `macos-fat-archive` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the macos fat archive scenario rather than defining the scenario payload itself. The file has 20 lines and participates in dynamic-library output. Initial content cues: `use run_make_support::{cc, llvm_ar, rustc};`; `fn main() {`; `cc().args(&["-arch", "arm64", "-arch", "x86_64", "native-library.c", "-c"])`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `cc`, `llvm_ar` to build, run, and inspect artifacts. Observed outcomes include inspects LLVM-produced artifacts; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{cc, llvm_ar, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `cc`
- run-make helper/tool `llvm_ar`

## Integration Points
Listed sibling integration files: `lib.rs`, `native-library.c`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: inspects LLVM-produced artifacts; runs a produced binary.
