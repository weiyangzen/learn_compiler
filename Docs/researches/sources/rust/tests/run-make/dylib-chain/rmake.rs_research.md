# Research: sources/rust/tests/run-make/dylib-chain/rmake.rs

## Purpose
This is the run-make orchestration script for the `dylib-chain` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the dylib chain scenario rather than defining the scenario payload itself. The file has 23 lines and participates in dynamic-library output. Initial content cues: `use run_make_support::{dynamic_lib_name, rfs, run, run_fail, rustc};`; `fn main() {`; `rustc().input("m1.rs").arg("-Cprefer-dynamic").run();`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support`, `dynamic_lib_name` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{dynamic_lib_name, rfs, run, run_fail, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `dynamic_lib_name`

## Integration Points
Listed sibling integration files: `m1.rs`, `m2.rs`, `m3.rs`, `m4.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; runs a produced binary.
