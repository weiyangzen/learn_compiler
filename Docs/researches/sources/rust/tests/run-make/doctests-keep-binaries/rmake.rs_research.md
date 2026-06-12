# Research: sources/rust/tests/run-make/doctests-keep-binaries/rmake.rs

## Purpose
This is the run-make orchestration script for the `doctests-keep-binaries` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the doctests keep binaries scenario rather than defining the scenario payload itself. The file has 66 lines and touches rustdoc or doctest behavior. Initial content cues: `use std::path::Path;`; `use run_make_support::rfs::{create_dir, remove_dir_all};`; `use run_make_support::{run, rustc, rustdoc};`

## Important APIs/Data Structures
- function `setup_test_env`
- function `check_generated_binaries`
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `rustdoc` to build, run, and inspect artifacts. Observed outcomes include drives rustdoc/doctest behavior; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use std::path::Path`
- Rust `use run_make_support::rfs::{create_dir, remove_dir_all}`
- Rust `use run_make_support::{run, rustc, rustdoc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `rustdoc`

## Integration Points
Listed sibling integration files: `t.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
doctest behavior depends on rustdoc harness construction, temporary directories, and output format stability. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: drives rustdoc/doctest behavior; contains explicit checking logic; runs a produced binary.
