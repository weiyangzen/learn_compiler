# Research: sources/rust/tests/run-make/extern-fn-reachable/rmake.rs

## Purpose
This is the run-make orchestration script for the `extern-fn-reachable` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the extern fn reachable scenario rather than defining the scenario payload itself. The file has 46 lines and exports stable symbol names, uses an explicit extern ABI, participates in dynamic-library output, touches dependency-file output. Initial content cues: `use std::collections::BTreeSet;`; `use run_make_support::object::{self, Object};`; `use run_make_support::{dynamic_lib_name, is_darwin, path, rfs, rustc};`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `diff`, `dynamic_lib_name` to build, run, and inspect artifacts. Observed outcomes include contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use std::collections::BTreeSet`
- Rust `use run_make_support::object::{self, Object}`
- Rust `use run_make_support::{dynamic_lib_name, is_darwin, path, rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `diff`
- run-make helper/tool `dynamic_lib_name`

## Integration Points
Listed sibling integration files: `dylib.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: contains explicit checking logic; runs a produced binary.
