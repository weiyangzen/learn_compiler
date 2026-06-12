# Research: sources/rust/tests/run-make/embed-metadata/rmake.rs

## Purpose
This is the run-make orchestration script for the `embed-metadata` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the embed metadata scenario rather than defining the scenario payload itself. The file has 89 lines and participates in dynamic-library output. Initial content cues: `use run_make_support::rfs::{create_dir, remove_file, rename};`; `use run_make_support::{Rustc, dynamic_lib_name, path, run_in_tmpdir, rust_lib_name, rustc};`; `#[derive(Debug, Copy, Clone)]`

## Important APIs/Data Structures
- function `crate_type`
- function `add_extern`
- function `main`
- function `lookup_rmeta_in_lib_dir`
- function `lookup_rmeta_through_extern`
- function `lookup_rmeta_missing`
- function `build_dep_rustc`
- enum `LibraryKind`
- impl `LibraryKind`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support`, `dynamic_lib_name` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; checks stderr text; runs a produced binary.

## Dependencies
- Rust `use run_make_support::rfs::{create_dir, remove_file, rename}`
- Rust `use run_make_support::{Rustc, dynamic_lib_name, path, run_in_tmpdir, rust_lib_name, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `dynamic_lib_name`

## Integration Points
Listed sibling integration files: `dep1.rs`, `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
debug metadata checks can vary with platform defaults, debuginfo format, and optimization level. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; checks stderr text; runs a produced binary.
