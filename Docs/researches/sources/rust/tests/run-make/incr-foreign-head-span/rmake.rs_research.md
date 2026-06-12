# Research: sources/rust/tests/run-make/incr-foreign-head-span/rmake.rs

## Purpose
This is the run-make orchestration script for the `incr-foreign-head-span` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the incr foreign head span scenario rather than defining the scenario payload itself. The file has 22 lines and touches incremental compilation state. Initial content cues: `use run_make_support::{rfs, rust_lib_name, rustc};`; `fn main() {`; `rustc().input("first_crate.rs").incremental("incr").crate_type("lib").run();`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `target` to build, run, and inspect artifacts. Observed outcomes include runs a produced binary.

## Dependencies
- Rust `use run_make_support::{rfs, rust_lib_name, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `first_crate.rs`, `second_crate.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. incremental compilation tests depend on stable cache paths, file timestamps, and dependency graph invalidation.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: runs a produced binary.
